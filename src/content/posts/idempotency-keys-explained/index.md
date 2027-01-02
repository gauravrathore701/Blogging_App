---
title: "Idempotency keys: how APIs make retries safe"
description: "Why a timed-out POST leaves you unsure if it ran, and how an idempotency key lets the client retry without charging twice: what the server stores, the four cases, and the trade-offs."
date: 2027-01-01
category: tech
tags: ["backend-concepts", "api-design", "reliability", "http"]
draft: false
---

The [hedged requests post](/blog/posts/hedged-requests-explained/) ended on a promise. Retrying a read is harmless, but retrying a write can do the write twice, and the fix I pointed to was an **idempotency key**. This post is about that fix: what the key is, what the server keeps, and what the client gets back when it retries. These are my notes on it.

## A timeout doesn't tell you what happened

Say your app sends `POST /charges` to take 500 from a customer's card, and the request times out. There are two possibilities:

- The request never reached the server, so nothing happened.
- The server charged the card, and the reply got lost on the way back.

From the client's side these look exactly the same. If you retry and it was the second case, the customer pays twice. If you don't retry and it was the first case, the payment never happened.

AWS's Malcolm Featonby describes the same trap with EC2's `RunInstances` call in the Amazon Builders' Library. After a timeout, "It's not clear whether the singleton workload is running or not," and a blind retry "could result in multiple workloads."

## POST is the method you can't safely repeat

HTTP already has a word for requests that are safe to repeat. RFC 9110 calls a method idempotent if "the intended effect on the server of multiple identical requests with that method is the same as the effect for a single such request."

By that definition, `GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT` and `DELETE` are idempotent. Deleting the same order twice still leaves it deleted. `PUT` sets a value, and setting it twice leaves the same value. `POST` is not on the list. Two `POST /charges` are two charges.

RFC 9110 also says a client "SHOULD NOT automatically retry a request with a non-idempotent method unless it has some means to know that the request semantics are actually idempotent". An idempotency key is that means. It turns one particular `POST` into something safe to repeat.

## The idea: one key per operation, sent on every retry

The client makes up a random, unique string before the first attempt and sends it with the request, usually as a header. Stripe suggests a V4 UUID and the IETF draft recommends a UUID; the key below is shortened:

```
POST /charges
Idempotency-Key: "k7Qm2xR9pL4vT8nB"

{"amount": 500}
```

If the request times out, the client retries with **the same key**. The server remembers every key it has seen, together with the response it gave. When a key comes back, the server doesn't charge again. It sends back the saved response from the first time.

AWS calls this "a unique caller-provided client request identifier". In the EC2 API it's the `ClientToken` parameter. The AWS CLI generates one for you if you leave it out, so its automatic retries reuse it.

## Why the client makes the key, not the server

You might think the server could spot duplicates by itself, by looking at the request body: same amount, same card, so it must be a retry. AWS explains why not. The caller may really want two identical things. It's possible that "the caller actually wants two identical EC2 instances." A customer can also buy the same item for 500 twice on purpose.

Only the client knows whether a second request is a retry or a new operation. So the client makes one key per operation, not per attempt. A new purchase gets a new key, and every retry of that purchase reuses the old one.

## What the server keeps, and the four cases

For each key the server stores a small record:

- the key itself,
- a **fingerprint** of the request body, such as a hash of it,
- whether the original request is still running or finished,
- the response it sent: the status code and body.

When a request arrives with a key, there are four cases. The IETF's [Idempotency-Key header draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) suggests what to do in each:

- **New key.** Process the request normally and save the response.
- **Known key, original finished.** Don't run it again. Return a response "consistent with the request being completed", in practice the saved one.
- **Known key, original still running.** Two copies are in flight at once, for example a client that timed out quickly and retried. The draft says to reply `409 Conflict`, and Stripe tells clients to wait and retry with the same key.
- **Known key, different body.** The client reused a key by mistake. The draft says to reply `422 Unprocessable Content` instead of guessing. AWS also rejects it: it returns a validation error for a parameter mismatch because "it is safest to assume that the customer intended a different outcome."

The fingerprint is what makes the last case possible. The draft notes that a server without one "cannot detect a key reused with a different payload, and handles such a request as a duplicate." The client would get back the response to a different request.

If the API requires a key and the client sent none, the draft suggests `400 Bad Request`.

## Saving the record and doing the work together

The record has to be written in the same step as the work. AWS calls this an "all or nothing" process. Otherwise there are two bad gaps:

- The charge happens, but the server crashes before it saves the key. The retry looks new and charges again.
- The key is saved as done, but the charge fails. Every retry gets the saved "success" and the money never moves.

With a database, the simple version is to put the charge and the saved response in one transaction. The server also claims the key before it starts the work, by inserting an "in progress" row, so a second copy that arrives mid-way finds the key and gets the `409` instead of starting a second charge. A unique constraint on the key column makes sure only one copy can insert that row. The claim needs a timeout, though: if the server crashes after claiming the key but before the charge commits, the key stays "in progress" and every retry gets `409` until the claim expires.

## Three charges without a key, one with

I wanted to see the difference for myself, so I wrote a small Python script and ran it on my Pi (Python 3.13.5, SQLite 3.46.1). It has a fake `charge()` handler backed by an in-memory SQLite table, and the client tries up to three times. On every attempt except the third, the handler commits the charge and then "loses" the reply by raising a timeout. A replay returns before that step, so without a key the client only hears back on its last try.

Without a key, every retry is a new charge:

```
without a key:
  try 1: timeout, retrying
  try 2: timeout, retrying
  try 3: 201 {'charge_id': 3, 'amount': 500}
  charges in db: (3, 1500)
```

The client saw one success, but the table has three charges adding up to 1500. That's the double charge from the start of the post, made worse by one more retry.

With a key, the second try finds the saved response and returns it. A replay doesn't charge anything, so there's no reply to lose:

```
with key 'k1':
  try 1: timeout, retrying
  try 2: 200 {'charge_id': 1, 'amount': 500}
  charges in db: (1, 500)
```

The response even has the same `charge_id` as the charge from try 1, the one the client never heard about.

Then the two error cases:

```
same key, different amount:
  422 {'error': 'key reused with a different body'}
same key while the first is still running:
  409 {'error': 'original request still running'}
  charges in db: (1, 500)
```

The "still running" case isn't a real race between two threads. I inserted an in-progress row for the key by hand to see what the second copy gets. Either way, the table still holds the one charge.

## Stripe, AWS and the IETF all use a client key

**Stripe** (API v1) takes an `Idempotency-Key` header on every `POST`. Its docs suggest V4 UUIDs or another random string, allow up to 255 characters, and warn against using emails or other personal data as keys. Some details worth knowing:

- Stripe saves the status code and body of the first request once the endpoint starts running. Retries return that saved response, "including `500` errors."
- A replayed response carries the header `Idempotent-Replayed: true`.
- Keys are removed once they're at least 24 hours old. A key reused after that is treated as a new request.
- If the request fails validation, or clashes with a copy that's still running, nothing is saved and you can retry. If a `409` says another request with the same key is still running, wait, then retry with the same key and the same parameters.
- Don't send keys on `GET` or `DELETE`. They have "no effect" there, because those are already idempotent.

**AWS** uses a `ClientToken` parameter on calls like `RunInstances` instead of a header. The AWS CLI fills it in automatically. A repeat gets "a semantically equivalent response", not a `ResourceAlreadyExists` error, so the calling code never has to know a retry happened.

**The IETF draft** is trying to standardise the header for everyone. The current version, draft 09 from November 2026, defines `Idempotency-Key` as a Structured Header string and recommends a UUID for the value. It's still an Internet-Draft, not an RFC.

## Safe retries cost storage and care

Idempotency keys aren't free:

- **Storage.** Every key and its saved response has to be kept somewhere, and checked on every request.
- **Keys have to expire.** AWS says "it's impractical to retain that knowledge indefinitely." After a key is dropped, a retry with it counts as new, so clients have to stop retrying before then.
- **The client has to get it right.** A new key on every attempt protects nothing. A reused key on a new purchase either gets rejected or returns the old purchase's answer.
- **A replayed error is still an error.** Stripe replays a saved `500`, and its docs say to treat a `500` as indeterminate: the operation "might have produced side effects." The key stops the charge from running twice. It doesn't tell you whether the first one finished.
- **It only covers one API call.** If your handler also sends an email or calls another service, those calls need to be safe to repeat too, or the retry will repeat them even though the charge isn't repeated.

## The one-paragraph version

A timed-out write leaves the client unsure whether it ran, and retrying a `POST` can do it twice. An idempotency key fixes that. The client makes one random key per operation and sends it on every retry. The server stores the key, a fingerprint of the body and the response, and it saves the record and does the work in one atomic step. A repeat gets the saved response back. A repeat that arrives while the original is still running gets `409`, and a key reused with a different body gets `422`. Stripe's v1 API does this with an `Idempotency-Key` header and 24-hour keys, AWS with a `ClientToken`, and the IETF is standardising the header. The costs are storage, an expiry window, and clients that have to keep one key per operation.

## Where I learned this

These are the pages I read while writing this post. Each claim above comes from one of them, apart from the output in "Three charges without a key, one with", which comes from running the script on my Pi, and the transaction sketch in "Saving the record and doing the work together", which is my own reasoning:

- [Malcolm Featonby, *Making retries safe with idempotent APIs*, Amazon Builders' Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/). The `RunInstances` example, client request identifiers, equivalent responses, parameter mismatch, atomicity and retention.
- [RFC 9110, section 9.2.2: Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2). The definition, which methods are idempotent, and the rule about automatic retries.
- [The Idempotency-Key HTTP Header Field, draft 09](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/). The header format, fingerprints, and the 409, 422 and 400 cases.
- [Stripe API: Idempotent requests](https://docs.stripe.com/api/idempotent_requests). Key format and length, what is saved, the 24-hour window, and `POST` only.
- [Stripe: Low-level error handling, idempotency](https://docs.stripe.com/error-low-level#idempotency). `Idempotent-Replayed`, retrying after a `409`, and treating a `500` as indeterminate.
