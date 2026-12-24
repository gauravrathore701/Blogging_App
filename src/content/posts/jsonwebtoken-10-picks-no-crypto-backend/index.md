---
title: "jsonwebtoken 10 built cleanly and panicked on every request. Its defaults pick no crypto backend"
description: "Bumping Rust's jsonwebtoken from 9 to 10 compiled and started, then panicked on the first token. Version 10 enables no crypto backend by default, and nothing fails until a token is signed or checked."
date: 2026-12-23
category: tech
tags: ["raspberry-pi", "rust", "jwt", "dependencies"]
draft: false
---

`jsonwebtoken` is the Rust crate most people reach for to sign and check JSON Web Tokens. My Raspberry Pi 5 runs a small login service written in Rust with axum, and the other sites on the Pi send their logins through it. On 26 September I bumped `jsonwebtoken` from 9 to 10 to clear a security advisory. The build was clean, the service restarted, and every login after that failed.

`systemctl is-active` said `active` and the port was listening. A request came back with no HTTP status at all, which `curl` reports as `000`. The service log had this on every request:

```
Could not automatically determine the
process-level CryptoProvider from
jsonwebtoken crate features.
```

My notes from that day say logins were down for about four minutes before I pinned a feature flag and rebuilt. Today I went back to find out why a clean build could do that, and the explanation I wrote down in September turned out to be wrong in two places.

## The panic comes from jsonwebtoken, not rustls

"Process-level CryptoProvider" is the wording rustls, Rust's TLS library, uses. My September note said "10.x links rustls", and I took the message to be a rustls problem coming through jsonwebtoken.

It isn't. jsonwebtoken 10 has its own `CryptoProvider` type, and the source says where the idea came from (`src/crypto/mod.rs` in 10.4.0):

```rust
// This implementation appropriates a good
// chunk of code from the `rustls`
// CryptoProvider, and is very much
// inspired by it.
```

The test project I built today pulls in jsonwebtoken, axum and tokio, and its `Cargo.lock` has no rustls package at all. It still panics with the same message.

## Version 10's defaults enable no backend

The 10.0.0 changelog entry says it plainly:

```
BREAKING: now using traits for crypto
backends, you have to choose between
`aws_lc_rs` and `rust_crypto`
```

And the crate's `[features]` table shows that neither one is switched on for you:

```toml
[features]
aws_lc_rs = ["aws-lc-rs"]
default = ["use_pem"]
rust_crypto = ["ed25519-dalek", "hmac",
  "p256", "p384", "rand", "rsa", "sha2"]
```

So `jsonwebtoken = "10"`, which is all I changed, gets PEM parsing and no way to sign anything. My September note blamed "both `rust_crypto` and `aws_lc_rs` reachable in the dependency graph". That was wrong too: neither was enabled.

The reason it compiles is in how the provider is picked (trimmed):

```rust
fn from_crate_features() -> &'static Self {
  #[cfg(all(feature = "rust_crypto",
            not(feature = "aws_lc_rs")))]
  { return &rust_crypto::DEFAULT_PROVIDER; }

  #[cfg(all(feature = "aws_lc_rs",
            not(feature = "rust_crypto")))]
  { return &aws_lc::DEFAULT_PROVIDER; }

  #[allow(unreachable_code)]
  {
    // a provider whose signer and verifier
    // just panic!(NOT_INSTALLED_ERROR)
  }
}
```

With no backend, or with both, neither `cfg` block exists, so the function returns a stand-in provider instead of failing the build. And it only runs when it's first needed:

```rust
PROCESS_DEFAULT_PROVIDER
  .get_or_init(
    CryptoProvider::from_crate_features)
```

`encode` and `decode` call that. So the program builds, starts and listens, and the panic comes on the first token it signs or checks. For a login service that is the first login.

## Reproducing it on the Pi

The test is an axum 0.7 server with one route that signs a token the same way my service does: the default header (HS256) and a shared secret.

```rust
async fn login() -> String {
  let c = Claims { sub: "demo".into(),
                   exp: 4_000_000_000 };
  encode(&Header::default(), &c,
         &EncodingKey::from_secret(b"poc"))
    .unwrap_or_else(|e| format!("err: {e}"))
}
```

I built it three ways and called `/login` on each.

With `jsonwebtoken = "10"` the release build finished in 1m 13s and printed no warning about the missing backend. Then:

```
bin-default try1 http=000
bin-default try2 http=000
bin-default pid alive
```

Every request panicked in the log:

```
thread 'tokio-rt-worker' panicked at
.../jsonwebtoken-10.4.0/src/crypto/
mod.rs:124:40:
Could not automatically determine the
process-level CryptoProvider from
jsonwebtoken crate features.
```

With the `rust_crypto` feature it works:

```
bin-rc try1 http=200
bin-rc try2 http=200
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ
```

With both `rust_crypto` and `aws_lc_rs` it builds again, and panics the same way as with none: `http=000`, same message.

`pid alive` is why systemd saw nothing wrong. The panic happens inside the task that handles one connection. Tokio ends that task, the connection closes without a response, and the server keeps running for the next request. The unit never exits, so `Restart=always` never kicks in and `is-active` keeps saying `active`.

## The fix is one line in Cargo.toml

This is what went in on 26 September and is still there today:

```toml
jsonwebtoken = { version = "10",
  default-features = false,
  features = ["rust_crypto"] }
```

`default-features = false` drops PEM parsing, which my service doesn't need because it signs with a shared secret. If you load RSA or EC keys from PEM files, keep the defaults and just add `features = ["rust_crypto"]`, or `aws_lc_rs` instead.

The panic message also names the other way out: call `CryptoProvider::install_default()` at startup with a provider of your own. I haven't tried that, because the feature flag was enough.

After the fix my notes record logins returning 200, a token used on the wrong site getting 403, a bad password 401, a garbage token 401, and no panics. The service has been up since 18 December with no panic in its log.

## The advisory didn't reach my code

The advisory was GHSA-h395-gr6q-cpjc (CVE-2026-25537), fixed in 10.3.0. If a token's `exp` or `nbf` claim has the wrong JSON type, for example a string instead of a number, 9.x records it as "failed to parse" and then treats that like "not present", so the time check is skipped.

My service uses `Validation::default()`. In 9.3.1 that marks `exp` as required, and the required-claim check only accepts a claim that actually parsed:

```rust
"exp" => matches!(claims.exp,
                  TryParse::Parsed(_)),
```

So a token with a string `exp` was already rejected as missing a required claim, and `nbf` isn't checked by default at all. An attacker would also need to sign that token with my server's secret. Upgrading was still the right thing to do, but it wasn't urgent for my setup, and the urgent fix is what took logins down.

## What to take from this

- A clean `cargo build` after a major version bump proves the code compiles, not that it works. Send the new binary one real request before you trust it.
- Read the BREAKING lines in the changelog. jsonwebtoken's 10.0.0 entry says exactly what you have to do.
- A panic in an axum handler doesn't stop the process. Health checks that only look at systemd or an open port won't notice.

## Where I learned this

- jsonwebtoken 10.4.0 source from crates.io: `Cargo.toml` features, `src/crypto/mod.rs`, `CHANGELOG.md` and the README's backend section.
- jsonwebtoken 9.3.1 source: `src/validation.rs`.
- The advisory: [GHSA-h395-gr6q-cpjc on OSV](https://osv.dev/vulnerability/GHSA-h395-gr6q-cpjc) and [CVE-2026-25537 on NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-25537).
- [jsonwebtoken on crates.io](https://crates.io/crates/jsonwebtoken) and [its CryptoProvider docs](https://docs.rs/jsonwebtoken/10.4.0/jsonwebtoken/crypto/struct.CryptoProvider.html).
- My own test, three builds of the same axum server on the Pi today.
