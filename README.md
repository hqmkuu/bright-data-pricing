# Bright Data pricing: what 1,000 requests cost, when the $499 plan pays off, and what the coupon leaves out (every plan compared)

Bright Data's scraping APIs bill **$1.50 per 1,000 successful requests** on pay-as-you-go. Residential proxies list at **$8 per GB**, shown at $4 per GB for the first three months with code RESIGB50. Every product also carries its own **$499-a-month** Scale plan, and if you're pulling a few hundred thousand pages or search results a month, the free credits plus pay-as-you-go will almost certainly cost less than any commitment.

What follows is the full plan table, the arithmetic that decides which meter a job runs on, and the billing rules that determine whether the published rate is what you actually pay in month four. Figures come from Bright Data's public pricing pages as read by several independent trackers between October and December 2026; where those readings disagree, the number is left out rather than averaged.

> **Quick pick.** Scraping under roughly 330,000 requests a month: Web Unlocker or SERP API on pay-as-you-go, spending the 5,000 free credits first. Proxy-only work against sites that don't screen IP type: datacenter IPs from $1.40 per IP per month. Sites that do screen: ISP at $1.80. Residential at $8 per GB only when the job truly needs rotating consumer IPs. 👉 [Start on the free credits and current pay-as-you-go rates](https://get.brightdata.com/1i6720kvc3fm)

## Every Bright Data plan, and the meter behind it

Bright Data sells five different meters: per successful request, per record, per GB of browser traffic, per GB of proxy traffic, and per IP per month. The same scrape can land on any of them, and the totals diverge sharply once pages get heavy. All prices are US dollars, billed monthly.

| Plan | Billing unit | Pay-as-you-go | Scale or commitment | Fits | Get it |
| --- | --- | --- | --- | --- | --- |
| Free API credits | credit = 1 request or 1 record | 5,000 credits/month, shared across Web Unlocker, SERP, Web Scraper and Browser APIs, no card | Ends when you move to a prepaid plan | Testing a target before committing | [Claim the 5,000 free credits](https://get.brightdata.com/1i6720kvc3fm) |
| Web Unlocker API | per 1,000 successful requests | $1.50 | $499/mo for 383,000 requests, then $1.30/1,000 | Pages behind anti-bot and CAPTCHA walls | [Web Unlocker rates](https://get.brightdata.com/1i6720kvc3fm) |
| SERP API | per 1,000 successful requests | $1.50 | $499/mo for 380,000 requests, then $1.30/1,000 | Search results at volume, multiple engines | [SERP API rates](https://get.brightdata.com/1i6720kvc3fm) |
| Web Scraper API | per 1,000 records | $1.50 | $499/mo for 384,000 records, then $1.30/1,000 | Popular sites with prebuilt scrapers | [Scraper API rates](https://get.brightdata.com/1i6720kvc3fm) |
| Browser API (Scraping Browser) | per GB of browser traffic | $8/GB, no commitment | $499/mo for 71 GB (about $7.03/GB) | JavaScript rendering, clicks, logins, pagination | [Browser API rates](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, pay as you go | per GB | $8 list, $4 with RESIGB50 for 3 months | — | Rotating consumer IPs, country/state/city/ASN targeting | [Residential rates](https://get.brightdata.com/1i6720kvc3fm) |
| Residential, monthly | per GB against a minimum | — | $499 at $7/GB, $999 at $6/GB, $1,999 at $5/GB; over 1 TB custom | Steady residential volume, roughly 71 GB/month and up | [Residential plans](https://get.brightdata.com/1i6720kvc3fm) |
| Datacenter proxies | per IP per month, 10 IP minimum | — | $1.40/IP at 10 ($14), $1.00 at 100, $0.95 at 500, $0.90 at 1,000 ($900) | Volume requests to sites that don't screen IP type | [Datacenter IP pricing](https://get.brightdata.com/1i6720kvc3fm) |
| ISP proxies | per IP per month, 10 IP minimum | — | $1.80/IP at 10 ($18), $1.45 at 100, $1.40 at 500, $1.30 at 1,000 ($1,300) | Static residential IPs, logins that must persist | [ISP pricing](https://get.brightdata.com/1i6720kvc3fm) |
| Mobile proxies | not published | not published | not published | Mobile-carrier targets | [Check mobile availability](https://get.brightdata.com/1i6720kvc3fm) |
| Enterprise | custom contract | custom | Volume discounts, account manager, premium SLA, SSO on Web Unlocker | Multi-product contracts | [Request an Enterprise quote](https://get.brightdata.com/1i6720kvc3fm) |

Two notes on that table. The ISP and datacenter tiers are printed without a network label, so "$1.80 down to $1.30" is inferred as ISP from the price level; confirm the label in the dashboard before you buy. Mobile has no public price at all, and the mobile link on the pricing page redirects to the general proxy page. Each IP-based plan includes 100 GB of monthly fair-use traffic per IP, with "additional charges may apply" above it and no published overage rate.

## Which meter does your job run on?

Run the published rates against each other and the choice between Web Unlocker and the Browser API comes down to page weight. **$1.50 per 1,000 requests equals $0.0015 a request; $8 per GB equals roughly $0.000008 a kilobyte.** The lines cross at about **190 KB of transfer per page**. Lighter than that, paying by the gigabyte is cheaper. Heavier, and per-request billing wins, which is most modern sites.

The Scale plans have their own crossover points, and they're easy to check: $499 ÷ $1.50 per 1,000 works out to about **333,000 requests a month**, and $499 ÷ $8 works out to about **62 GB** for the Browser API. Below those volumes the $499 plan costs more than metered billing for the same work. Above them, it costs less and the overage rate ($1.30 per 1,000) only applies past the included allowance.

| Job | Meter | Cost at published rates |
| --- | --- | --- |
| 100,000 SERP queries a month | SERP API, $1.50/1,000 | $150 |
| 30,000 pages a month (1,000 a day) | Web Unlocker, $1.50/1,000 | $45 |
| 1,000,000 pages a month | Web Unlocker pay-as-you-go | $1,500 |
| 50 GB of residential traffic a month | $8/GB pay as you go | $400 |
| The same 50 GB on a commitment | $499 minimum | $499, unused traffic gone |

Those are arithmetic on published unit prices, before tax and before any downstream cleaning or storage. The last two rows are the one people get wrong: a $499 plan billed against $7/GB traffic only beats the $8/GB metered rate somewhere around **71 GB a month**, and during the three-month coupon window the metered rate is $4/GB, so the commitment looks expensive for a full quarter. If your residential volume is 50 GB a month, pay-as-you-go is cheaper and there's nothing to lose.

One caveat on the Browser API numbers: if your job needs JavaScript rendering and clicks, the $8/GB rate isn't optional, whatever the page weight says. Block images and fonts on those runs, because every byte of them is billed and none of them carry data you need.

## What the price list doesn't tell you

The headline rates are accurate. The bill is decided by nine things that sit outside them.

**The coupon has an expiry date.** Residential drops from $8 to $4 per GB with RESIGB50, and from $7 to $3.50 on the $499 plan. In month four it doubles back. Budget the job at $8/GB, not $4, unless you know it ends inside the promo window. There's a second code, API60, advertised at 60% off for three months on the Scraper API; Bright Data doesn't say which plans it applies to, so treat it as a maybe.

**Unused commitment disappears.** A $499 plan that pushes 50 GB still costs $499. The commitment is charged automatically on the 1st, the first month is prorated by the days you were active, and nothing rolls over.

**Bandwidth is billed in both directions.** Billable traffic is request headers and body plus response headers and body. POST-heavy work costs more than the page sizes suggest.

**Proxies aren't in the free tier.** The 5,000 monthly credits cover Web Unlocker, SERP, Web Scraper, the Browser API and Scraper Studio only. Proxy networks get a one-time $2 trial credit valid for seven days, plus $5 when you add a payment method. Documentation also lists 1 GB a month free for the Browser API, and it isn't clear whether that stacks with the credits.

**KYC comes first, and it takes days.** Residential and mobile traffic is blocked until the compliance review clears, which may include a video call. Don't plan a launch around same-day access.

**The balance rules are hard stops.** You get an email at 85% of your balance. At 100%, the account is suspended until you add funds. Auto-recharge exists for a reason.

**Spend caps lag by 15 minutes.** A proxy zone can carry a daily limit, but it's recalculated every 15 minutes, so a zone can overspend by up to a quarter-hour of traffic. The pay-as-you-go API products support monthly caps instead.

**There is no annual discount.** Nothing on Bright Data's pricing pages offers a lower rate for yearly billing, on any product.

**Every product is a separate meter.** A pipeline that uses residential proxies, Web Unlocker and the Browser API pays three bills, and only the API products share free credits. Currency adds a small wrinkle: USD is binding, and local-currency figures on the page are indicative only.

New accounts do get the first deposit matched 1:1 up to **$500**, which is the most concrete discount on the site. 👉 [See how the deposit match and free credits apply to a first order](https://get.brightdata.com/1i6720kvc3fm)

## Where Bright Data is the expensive option

It usually is. Whether that matters depends on what happens when your scraper hits the target.

| Option | Published pricing | Where it wins | Where it doesn't |
| --- | --- | --- | --- |
| TinyFish | TinySearch free at 30 requests/minute and 500/hour; TinyFetch free at 1,000 URLs/day; TinyBrowser $0.002/minute (about $0.12/hour) with residential proxies included | Free search and page fetching inside the caps; browser work on ordinary commercial sites | No CAPTCHA solving. Anti-bot blocks and login walls come back as per-URL errors, so those pages yield nothing |
| Scrape.ly Store and Evomi | Store actors from $1.27 per 1,000 Amazon products and $0.153 per 1,000 Google Maps reviews, with $5 of free usage monthly; Evomi residential $0.99/GB pay as you go, $0.49/GB on the 100 GB plan | Named sites that already have a scraper, and cheap raw residential traffic | Per-result pricing only covers sites someone has built for. There's no unblocker for arbitrary pages |
| CleanProxies | Dedicated ISP listed as low as $0.75/IP/month (100 IPs $149, 1,000 IPs $990, unmetered); residential as low as $0.63/GB with traffic that doesn't expire | Proxy-only workloads where you already run your own scraper | No unlocker. Retries, rendering and CAPTCHA are your problem |

Oxylabs is the closest like-for-like proxy network if residential coverage is the deciding factor.

Here's the honest version of that table: for plain proxy traffic, Bright Data is two to ten times the price of the specialists. What the $1.50 per 1,000 buys is the part the cheap options skip. Web Unlocker handles proxy rotation, CAPTCHA solving and bot detection, and bills only successes. A blocked page on a cheaper stack is a failed request you still spent engineering time on.

## How to choose, by situation

**A few thousand pages, or a pilot.** Use the 5,000 free credits, then pay as you go. Don't touch a commitment.

**Search results or unblocked pages above roughly 330,000 requests a month.** The $499 Scale plan, and check that your volume clears the line before the first invoice.

**Browser automation above about 62 GB a month.** The $499 Browser API plan. Below that, stay at $8/GB and cut page weight first.

**Proxy-only work against sites that don't check IP type.** Datacenter, from $1.40 per IP falling to $0.90 at 1,000 IPs.

**Sticky sessions for logged-in flows.** ISP, from $1.80 per IP falling to $1.30 at 1,000.

**Rotating consumer IPs.** Pay as you go at $8/GB, or $4 with the coupon, below roughly 71 GB a month. The $7/$6/$5 tiers only make sense once you're certain you'll consume the volume.

**Targets behind CAPTCHA walls.** This is the case Bright Data is built for, and the case where the cheaper APIs return nothing at all.

Before you pay, do two things. Measure the average transfer size of your target pages, because that single number decides between per-request and per-gigabyte billing and can swing the monthly cost by several times. Then decide whether the residential coupon lands inside your project window, because a job priced at $4/GB and run at $8/GB for nine months is a different budget.

👉 [Compare the pay-as-you-go rates and $499 Scale allowances on Bright Data's pricing pages](https://get.brightdata.com/1i6720kvc3fm)
