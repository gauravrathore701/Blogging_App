---
title: "Oracle charged my card four times. My cloud bill still says 0"
description: "Four ₹102 charges from \"Oracle Singapore\" on a free trial. My agent first said they weren't Oracle's. They were. How I checked the real bill, and two alarms for the first paid rupee."
date: 2026-11-29
category: tech
tags: ["oracle-cloud", "self-hosting", "billing", "monitoring"]
draft: false
---

On 6 November I opened my credit card app and found charges from "Oracle Singapore". Two on 3 November, one on 4 November, about ₹102 each. A fourth one, dated 8 November, turned up later.

The only Oracle thing I own is the free ARM VM I set up as a [failover twin for this Pi](/blog/posts/pi-failover-twin-part-1-a-standby-that-does-nothing/). It's on a free trial and was never upgraded. So either Oracle was billing for something it shouldn't, or something else was going on.

This is what the card showed, and what Oracle's own billing data says.

## The card, and my first wrong answer

The card lines, as they stood on 16 November:

```
date    merchant            amount (₹)
3 Nov   Oracle Singapore    102.37
3 Nov   Oracle Singapore    102.37
4 Nov   Oracle Singapore    102.27
8 Nov   Oracle Singapore    101.21
                     total  408.22
```

When I first asked the agent on my Pi about it, I only gave it the amounts, not the merchant name. It queried Oracle's Usage API, saw a cost of 0 on every line, and told me the charges came from somewhere else. Its reasoning was that they started on 3 November, and the Oracle account wasn't created until 4 November.

That was wrong. The screenshot I sent next said "Oracle Singapore" in plain text. The mistake was assuming nothing can charge a card before the account exists. Oracle's own docs say the card is checked "at the time of sign-up", which can come before the account exists.

## The API says I never upgraded

Oracle's SDK will tell you what kind of subscription you're on. This is today's output, with the IDs taken out:

```
payment_model      = FREE_TRIAL
subscription_tier  = FREE_AND_TRIAL
lifecycle_state    = ACTIVE
customer_country   = IN
currency           = SGD
time_created       = 2026-11-04T16:56:33Z
end_date           = 2026-12-03T23:59:59Z
promotion          = 400.0 SGD, 30 DAY,
                     is_intent_to_pay False
```

`time_created` is 22:26 IST on 4 November, so both 3 November charges came before the account existed. `is_intent_to_pay False` means the account was never upgraded to pay-as-you-go.

The currency explains the merchant name. The account is Indian and lives in the Mumbai region, but Oracle bills it in Singapore dollars. I don't know why Oracle bills my account that way. The API only says that it does.

## The bill is 0, and here's the proof

The Usage API gives cost per product. This is month to date for November, run this morning:

```
sku                             quantity  cost
Standard - A1                    1159.59   0.0
Standard - A1 - Memory           6957.52   0.0
Block Volume - Free                77.93   0.0
Outbound Data Transfer Zone 2       2.71   0.0
Monitoring Service - Retrieval      0.27   0.0
```

The VM is one `VM.Standard.A1.Flex` with 2 OCPUs and 12 GB of memory, plus a 100 GB boot disk. There are no other volumes and no backups.

I had believed the Always Free allowance for ARM was 4 OCPUs and 24 GB. That isn't what Oracle's page says now:

> All tenancies get the first 1,500 OCPU hours and 9,000 GB hours per month for free for VM instances using the VM.Standard.A1.Flex shape [...] For Always Free tenancies, this is equivalent to 2 OCPUs and 12 GB of memory.

So my VM isn't halfway into the free tier. It sits right at the edge. A 31-day month has 744 hours:

```
2 OCPU x 744 h  = 1,488 OCPU h  (free: 1,500)
12 GB  x 744 h  = 8,928 GB h    (free: 9,000)
```

That leaves 12 OCPU hours and 72 GB hours of headroom. One more OCPU or one more GB of memory, all month, would not fit. Storage is easier: Always Free includes 200 GB of block storage, boot disks included, and I use 100.

## Oracle's docs explain one charge, not four

Oracle's Free Tier page starts with a promise:

> Your credit card will not be charged unless you upgrade your account.

Its billing docs then describe exactly one charge at signup:

> When you sign up for the Free Tier, your credit card is authorized for $1 USD (or its equivalent in your country) at the time of sign-up.

And on getting it back:

> For both cases, the credit card authorizations are immediately reversed on the Oracle side. The vendor/banking institution at your location, however, decides how long it takes for the reversal to be processed.

That covers part of what happened. If signup took more than one attempt, that would explain more than one charge on 3 and 4 November. I don't have a record of how many attempts there were. It doesn't explain everything:

- There were four charges, not one. The 8 November charge came four days after the account was live, and I can't explain it.
- ₹101-102 each doesn't obviously look like $1 to me. I haven't proved what conversion and card fees went into that number, so I won't guess.
- As of 16 November, none of them had been reversed on the card. I haven't checked the statement since.

If they're still there on the next statement, the plan is Oracle's billing support first, then a dispute with the bank. Neither has happened yet.

## Two alarms for the first real rupee

Verification charges are annoying. A real bill that runs for a month without anyone noticing would be worse. So on 6 November I set up two alarms that don't depend on anyone remembering to check.

**1. An Oracle budget.** It's called `spend-alarm`, set to 1 SGD a month on the whole tenancy. It has two alert rules at 1%, so they fire at 0.01 SGD:

```
budget  spend-alarm  1.0 SGD  MONTHLY
  rule  ACTUAL    1.0  PERCENTAGE
  rule  FORECAST  1.0  PERCENTAGE
actual_spend 0.0  forecasted 0.0
```

`ACTUAL` fires on money already spent, and `FORECAST` fires when Oracle predicts you'll spend it. Both send email.

**2. A cron job on the Pi that posts to Discord.** Email is easy to miss, and the budget can't post to Discord directly. So a small Python script asks the Usage API for this month's cost every 6 hours and only says something if it's above 0:

```python
rows = usage.request_summarized_usages(
    RequestSummarizedUsagesDetails(
        tenant_id=tenancy,
        granularity="DAILY",
        query_type="COST",
        time_usage_started=month_start,
        time_usage_ended=tomorrow,
        group_by=["skuName"])).data.items
charged = [r for r in rows
           if (r.computed_amount or 0) > 0]
if charged:
    post_to_discord(...)
```

```
30 */6 * * * oci-cost-watch.py >> oci_cost_watch.log
```

It has run 92 times since 6 November. Every line in the log looks like this one from this morning:

```
2026-11-29 06:30 charged=0.00 SGD
```

One thing I haven't tested is whether the Usage API shows a non-zero cost for a paid product while trial credits are still covering it. That's why there are two alarms, not one.

## 3 December only bites if you oversized

The trial ends on 3 December. Oracle's Free Tier page is clear about what that means:

> After your trial ends, your account remains active. There is no interruption to the availability of the Always Free Resources you have provisioned.

The catch is for anyone who used trial credits to go past the free limits:

> If you have more OCI Ampere A1 Compute instances provisioned than are available for an Always Free tenancy, all existing OCI Ampere A1 Compute instances are disabled and then deleted after 30 days, unless you upgrade to a paid account.

> Paid resources that were provisioned with your credits during your free trial are reclaimed by Oracle unless you upgrade your account.

My VM is exactly 2 OCPUs and 12 GB with 100 GB of disk, so it should carry on. If I had sized it at 4 OCPUs and 24 GB, as I first believed was free, every ARM instance on the account would be disabled and then deleted after 30 days.

There's also a separate rule: Oracle may reclaim an Always Free VM that stays idle for 7 days, measured on CPU, network and memory use. That's a different problem, for another post.

## Five checks before you panic

- Check the merchant name before deciding it isn't Oracle. My agent got it wrong because I hadn't given it the name.
- Check `payment_model` and `is_intent_to_pay` on the subscription. If they say `FREE_TRIAL` and `False`, you haven't been upgraded.
- Check the Usage API. A cost of `0.0` on every SKU is the real bill.
- Size ARM VMs to 2 OCPUs and 12 GB in total if you want them to survive the end of the trial.
- Set a budget with an `ACTUAL` and a `FORECAST` rule before you need it.

The card charges are still an open question for me. The bill isn't.
