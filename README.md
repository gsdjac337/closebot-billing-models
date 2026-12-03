# CloseBot per message cost: what $0.012 covers, why Business overage runs at 2x, and how to size a real monthly bill (with resale math)

CloseBot's per message cost is **$0.012 on the Agency plan**, deducted from your wallet and rebillable to clients at whatever markup you set. The other two plans don't charge that way. Free includes 100 replies a month and then bills $0.08 for each one after that, while Business includes 500 messages per paid tier and pushes the overflow through a 2x overage rate drawn from a prepaid wallet, at a unit price CloseBot doesn't publish. What follows converts those rates into monthly invoices, covers the charges that sit outside the message rate, and works out what an agency actually keeps after reselling.

> **Quick pick.** Agencies reselling to clients: Agency at $397/month plus $0.012 per message. Running CloseBot on your own leads: Business, budget somewhere between $64 and $97 and confirm the number at checkout. Under 100 replies a month: stay on Free.
> 👉 [See the Agency plan and its $0.012 message rate](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## One question, three billing models

Agency is the only plan with a clean per-message price. CloseBot charges $0.012 for each message your agents send, takes it from your wallet over time, and lets you mark it up when you bill clients.

Business bundles messages into the subscription. Every paid tier includes 500 messages a month, and CloseBot's help documentation describes what happens past that ceiling as a "2x overage rate" drawn from your wallet. The documentation never states the base rate being doubled, so the overage has no published starting point. A November 2025 Black Friday page listed $0.01 to $0.04 per sent message over the limit, which is an older figure and doesn't match the 2x wording. Budget from your wallet balance rather than from a per-message number you can't verify. CloseBot's own FAQ puts it plainly: Business plans carry no per-message fee until you exceed the limit, at which point you switch on wallet-based overage protection.

Free is the easiest to model and the most expensive per message. 100 messages are included every month and message 101 costs $0.08, roughly seven times the Agency rate.

One exception cuts across all three. CloseBot counts one message as one segment unless you unlock the Agent Node and use its expanded options, such as many tools and unlimited instruction length. Billing then switches to token costs, and a single message can consume several segments. A November 2026 third-party review reports token usage carries an extra 20% for agencies. CloseBot's own documentation doesn't state that number, so treat it as something to confirm in your account.

## Every plan, with the three Business prices currently in circulation

| Plan | What you get | Price | Best for | Start |
| --- | --- | --- | --- | --- |
| **Free** | 100 AI replies/month, 1 seat, 1MB storage, unlimited agents, 5-action job flows, 2 of 5 AI providers | $0, then $0.08 per message over 100 | Testing, or under 100 replies a month | [Open a free account](https://app.closebot.com/settings?tab=subscription&fpr=li87) |
| **Business / Core** | 500 messages per paid tier, 1MB storage, unlimited agents; seats listed as 1 at +$5 in the docs and as unlimited on the plans page | **$64/mo** (page code and April 2026 help doc) / **$81/mo** billed as $970 a year / **$97/mo** per CloseBot's September 2026 post | Your own company's lead qualification and booking | [Check the Business price at checkout](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| **Agency** | Unlimited agents and sources, white-label client portal, rebilling, 1 seat included | **$397/mo + $0.012 per message** | Agencies reselling AI setters | [Start the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| **Growth** | HIPAA compliance, quarterly audits, 99.998% priority uptime, priority support, SLA | Custom quote | Regulated or high-volume operations | [Request Growth pricing](https://closebot.com/plans?fpr=li87) |

The Business row is genuinely unsettled, and no single number is safe to quote as current. The April 2026 help doc still sells four Business tiers by job flow count: $64 for one, $197 for three, $297 for ten, $397 for unlimited. The plans page presents one Core entry at $64 with unlimited seats and up to 100,000 AI replies. CloseBot's September 25, 2026 post describes "the new Business plan" at $97 with seats and uploads folded in, and $81 is simply $970 divided by twelve. The checkout page is the only figure that binds.

## Four charges that sit outside the $0.012

**Knowledge library storage.** Business includes 1MB and sells more at $0.10 to $3.00 per MB per month, cheaper the more you buy. Agency pays $0.006 per MB per day, about $0.18 per MB across a 30-day month, and can rebill it. Free is capped at 1MB with no upgrade path. CloseBot bills only the text it processes, so uploading a video costs whatever the transcript costs. For scale, 1MB of text is roughly 1,000 pages.

**User seats.** One user is included on paid plans. The plans documentation lists $5 per additional user on both Business and Agency, while the plans page advertises unlimited team seats on Core and the rebilling guide says CloseBot doesn't charge agencies for seats at all. Budget $5 per seat until your own account shows otherwise.

**Analytics.** An add-on priced from $27 a month at the 500-message tier up to $397.

**Your CRM.** A HighLevel or HubSpot subscription is a separate bill. CloseBot integrates natively with both and offers a standalone connection for other stacks, but it isn't the CRM.

👉 [See which Business tier matches your message volume](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## What three real setups pay each month

| Setup | The math | Monthly total |
| --- | --- | --- |
| Free, 500 replies | 100 included + 400 × $0.08 | **$32** |
| Business, 500 replies or fewer | Plan price, no message charge | **$64 to $97** depending on checkout |
| Agency, 1,000 client messages | $397 + 1,000 × $0.012 | **$409** |
| Agency, 10,000 client messages | $397 + 10,000 × $0.012 | **$517** |

The Free calculation is the one people get wrong. At 500 replies you're paying $32 for a plan with no extra seats, job flows capped at five actions, two of five AI providers and no live chat support. Once you're consistently past 400 messages, the extra $32 to $65 for Business buys back the seats and the restricted actions, and moves the overflow onto a wallet rate that is far below $0.08.

## The resale margin, worked out

CloseBot's own rebilling example sets messages at $0.02, seats at $100 and storage at $0.05, and you can set different markups per source, so one client can be priced differently from the next.

At $0.012 wholesale and $0.02 retail, 10,000 messages collect $200 and cost $120. Gross margin is **$80**, and that $80 does not touch the $397 subscription. To cover the base from message markup alone at $0.008 per message, you need 49,625 messages a month. Most agencies sit well under that, which is why the base gets covered by a platform fee, a seat markup, or storage rather than by message spread.

Two operational limits matter here. Rebilling runs through Stripe only, so without a Stripe account you track usage in the CloseBot dashboard and invoice outside the platform. Clients also don't need a seat to be billed: the payment method link lets them add a card without logging in.

👉 [Turn on client rebilling with the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## Why the per-message price looks different everywhere

The rate has moved twice. CloseBot's May 27, 2025 blog quoted $0.006 per message, and the 2025 Black Friday page repeated $0.006. A May 6, 2026 post split it: founding members and early adopters stay at $0.01, everyone else pays $0.012. The current help documentation and rebilling guide both use $0.012.

Discounts have the same problem. **CLOSEBOT100OFF** takes $100 off the first invoice on Business or Agency and comes from CloseBot's May 2026 post. The 2025 Black Friday offer of 50% off the first year, which put Business at $32 a month and Agency at $199, expired long ago and shouldn't be counted. A third-party deal page lists a Black Friday 2026 window running November 27 to December 2 with 50% off three months of monthly billing, but CloseBot hasn't published terms or a code for it publicly. Check inside the app before you plan around it.

## Where CloseBot is the wrong buy

- **You need voice.** CloseBot handles text channels only.
- **You need a price that holds still.** Plans and message rates changed twice in 2026, and the Business entry price currently exists in three versions.
- **You're under 100 replies a month.** Free covers it permanently, no card required.
- **You can't use Stripe and want in-platform rebilling.** Manual invoicing is the only fallback.
- **You want to bring your own AI key.** The plans page FAQ says bring-your-own-key isn't allowed because of the security risk it introduces. An April 2026 help doc said the opposite, that V2 requires your own API key and that CloseBot doesn't cover provider costs. Confirm with support before you build a cost model on either answer.

Reviews are strong but thin outside G2. As of November 2026 CloseBot holds 4.8 out of 5 on G2 from 196 reviews, with the summary noting ease of setup alongside a learning curve, and 4.5 out of 5 on Trustpilot from 19 reviews.

## How it lines up with the alternatives

GoHighLevel's built-in Conversation AI is billed per use or at $50 a month per sub-account for 1,000 responses, and it removes a separate subscription. Voiceflow's Pro plan was last published at $60 a month and covers chat, phone and SMS. 11x sells Julian chat from $2,417 a month billed annually. Artisan's Ava starts at $280 a month on its last readable self-serve pricing in October 2026. CloseBot sits in the middle of that range at $397 plus $0.012, and its differentiator is the white-label portal and per-source rebilling rather than a lower entry price.

CloseBot's marketing cites 1M+ booked appointments, 150,000+ daily messages, 1,000+ agencies, and an average client bill of $500 a month against HighLevel's $100. Those are the company's own figures, not independently audited.

## The decision rules

- **Under 100 replies a month:** Free, permanently, no card.
- **Your own business, 100 to 500 replies:** Business. Expect $64 to $97 and check the checkout total before paying.
- **Agency with paying clients:** Agency at $397 plus $0.012. Under roughly 50,000 messages a month, plan on covering the base with a platform fee rather than message markup.
- **HIPAA, audits or an SLA:** Growth, custom quoted.

Two things to confirm before you pay: the actual plan price shown at checkout, since the $64, $81 and $97 figures all appear on CloseBot's own pages, and whether your build triggers token billing through the Agent Node, which can turn one message into several segments. Paid plans carry a 7-day trial and there are no refunds, including on annual plans and wallet balances, so use the trial to test the volume you expect.

👉 [Start the 7-day trial and confirm the current plan price](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)
