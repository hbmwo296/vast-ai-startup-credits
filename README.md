# Vast.ai startup credits: how much do you get, who qualifies, and is it actually free? (Official fit criteria and the credit-match math)

Vast.ai's startup program matches your GPU spending with credits, dollar for dollar, up to a cap its team sets for each approved company. Spend $1,000 on the marketplace and you get $1,000 back in credits. Spend $2,500 and the match is $2,500. The program page states the rule without decoration: "No upfront giveaways. No free trials."

That last line is where a lot of searches go wrong. A Vast announcement from February 2026 advertised "$2,500 in free GPU credits," and the offer has since been rewritten as a spend match. Approval does not put a balance in your account. It gets you a commitment from Vast to return your verified compute spend as credits, up to an agreed ceiling.

If you already pay for GPU hours every month, that's still worth having. Inside the cap, the same budget buys roughly twice the compute, and Vast takes no equity for it. What follows is what's verified on the official page, what the third-party listings get right and wrong, and how to tell in about two minutes whether applying is worth your time.

> **Short version:** if you're training models, serving inference, or scaling a production workload and already spending on GPUs, apply — the match is free money against a bill you're paying anyway, there's no deadline, and it's non-dilutive. If you don't have committed GPU spend yet, skip it. Vast screens out exactly that case, and the platform has no free tier to fall back on.
>
> 👉 [Apply to the Vast.ai Startup Program](https://vast.ai/startup?ref_id=893641)

## How the credit match actually works

Four steps, and the order matters because nothing is paid in advance.

1. **Read the program page first.** The fit criteria are short and specific, and they decide whether the rest of the process is worth starting.
2. **Apply with your company stage and GPU workload.** Those are the two pieces of information the review turns on. A vague "we're exploring AI" gets you nowhere; "we fine-tune a 7B model weekly on 4×A100 and serve inference for 200 daily users" gives the team something to price.
3. **Agree the cap.** Vast contacts you to finalize the offer. The ceiling is set per company, based on stage and use case, so it is not a number you can look up before applying.
4. **Run GPUs, then get credits.** Spend is matched 1:1 against verified compute usage, up to your cap. Credits follow the spend, not the other way around.

Migration is not a project. Vast says most startups can move existing workloads with minimal changes and begin running jobs shortly after approval, and the platform ships preconfigured environments for Jupyter, Docker, RAPIDS, and Hugging Face, plus a model library and a large template catalog if you'd rather start from something that already runs.

One detail worth flagging: the February launch post promised 24/7 priority support for the duration of the credit period. The current program page doesn't repeat that promise, so get it confirmed in writing when your offer is finalized rather than assuming it carries over.

## The program at a glance

| Item | What's actually stated |
| --- | --- |
| Format | Dollar-for-dollar credit match on verified compute spend |
| Upfront credit | None. "No upfront giveaways. No free trials." |
| Official example tiers | $500 → $500 back; $1,000 → $1,000 back; $2,500 → $2,500 back |
| Cap | Set per applicant by company stage and use case; not published |
| Who it's for | Startups actively training, running inference, or scaling production |
| Who it's not for | Teams still evaluating AI, or seeking free compute with no committed spend |
| Equity taken | None (non-dilutive) |
| Referral required | No |
| Support | 24/7 priority support during the credit period, per the launch announcement |
| Coverage | Full GPU marketplace, from consumer cards to A100s and H200s |
| Billing | Per-second, pay only for what you use; no contracts, no minimums |
| Compliance | SOC 2 Type II; vetted-datacenter "Secure Cloud" filter; GDPR- and HIPAA-friendly configurations |
| Deadline | None announced; applications reviewed on a rolling basis |

There is no plan table to compare because Vast.ai isn't sold in plans. It's a marketplace: hosts list individual GPUs at their own prices, you rent by the second, and the startup program sits on top of that as a rebate. Anyone publishing a "Vast.ai pricing tiers" table with monthly package names is inventing them.

## Who gets approved, and who is wasting their time

Vast's own wording is the best filter available, so use it before you fill anything in.

**Good fit:** "Actively training models, running inference, or scaling a production workload. You have a real use case and you're building now."

**Not the right fit:** "Still evaluating whether AI is right for your business, or looking for free compute with no committed spend."

Two things follow from that. First, you need a workload in motion, not a plan for one. Second, "committed spend" is the price of entry, which is the same thing as saying the credits are a rebate.

A few practical points that don't appear on the main page but show up consistently across listings that re-checked the program in late 2026: bootstrapped companies can apply and no funding is required, no referral is needed, and the credits don't dilute you. Third-party trackers also list incorporation as a requirement and exclude students, researchers, and nonprofits. Vast's page doesn't spell that out, so if you're unincorporated, ask before you spend an afternoon on the application.

Vast does not publish its rejection reasons. That's the honest answer, and it's also the reason to lead with specifics: the two fields being reviewed are stage and workload, so make both concrete.

## The $2,500 question

$2,500 is the top figure in Vast's own example table, and it's the number that gets repeated everywhere. It is not a published ceiling.

The program page says approved companies get "a credit match up to a set amount," finalized by the team based on company stage and use case. One third-party directory lists $2,500 as the cap; another states plainly that the cap amount is not published. Vast's own wording supports the second reading: the ceiling is decided per applicant, and $2,500 is simply the largest example they show.

Plan accordingly. Ask for the cap in writing, and ask what happens to unmatched credits if you don't hit it inside the credit window. Neither question is answered on the public page.

## Is the compute itself any good?

Price is the reason most teams look at Vast in the first place. The company claims H100s, H200s, and B200s at up to 80% less than AWS, GCP, or Azure, with per-second billing, no long-term contracts, no minimums, and no waitlist or sales cycle to get started. Because hosts set their own rates, actual listings move constantly. A December 3, 2026 snapshot of on-demand listings put H100 SXM from about $1.73 per GPU-hour, A100 from about $0.53, and RTX 4090-class cards under $0.50. Treat those as an indication of the range, not a quote; check live prices for the card and region you need.

The operational side is more built out than the "cheap GPU marketplace" label suggests:

- **Security and compliance.** SOC 2 Type II, isolated instances, end-to-end encryption, and full control over the compute environment. The Secure Cloud filter restricts you to GPUs from vetted datacenter partners, and GDPR- and HIPAA-friendly configurations are available for regulated workloads.
- **Inference.** Vast Serverless runs inference through a managed API that routes each request to the most cost-effective GPU that meets your performance requirement, which removes instance management and capacity planning from the loop.
- **Scale.** Single GPU to full clusters on the same account, which matters if you'd otherwise be re-platforming at the point your workload outgrows the cheap tier.

👉 [Browse live GPU listings on Vast.ai](https://cloud.vast.ai/?ref_id=893641)

## What it doesn't do

**The platform isn't free, and there's no trial.** Vast.ai has no free plan and no free trial. You need a credit card or crypto to start, and the minimum is as little as $5 in credits. The startup credits are not a substitute for that: they arrive after verified spend, so you fund the first round yourself.

**Credits don't convert to cash.** They offset Vast usage. If your workload lives on another cloud for contractual or compliance reasons, the match doesn't help you there.

**You can't pre-calculate the offer.** With no published cap and case-by-case review, the program is a poor fit for anyone who needs a guaranteed number before committing engineering time.

**It won't rescue an unfocused application.** "Looking for free compute" is named on the page as a disqualifier.

## So should you apply?

Match your situation to one of these.

**You're running training or inference and your GPU bill is steady month to month.** Apply. Your effective cost per GPU-hour inside the cap drops by half, there's no equity, no referral, and no deadline to race. Do it before your next billing cycle rather than after.

**You're in a proof of concept with no committed spend.** Don't apply yet. Rent by the hour, keep the bill small, and come back once you have a workload with a real monthly number attached. An application with no spend behind it is the exact profile Vast says it turns down.

**Your budget is tiny.** Start with $5 in credits and run the experiment you actually need. The match becomes meaningful at the point where the spend is, not before.

Two things to confirm once Vast comes back with an offer: the cap in writing, including whether unmatched credits expire; and whether 24/7 priority support is included for your credit period. Everything else about the program is documented. Those two aren't.

👉 [Apply to the Vast.ai Startup Program](https://vast.ai/startup?ref_id=893641)
