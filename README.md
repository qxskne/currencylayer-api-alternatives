# Currency Exchange Rate API: Currencylayer Plans, Prices, and Where It Beats (or Loses to) the Alternatives

If you need a currency exchange rate API for a store, an invoicing system, a dashboard, or a trading tool, the honest answer is that Currencylayer is a good fit for a specific kind of project — and a poor one for some others. This page lays out its current plans, what each plan actually unlocks, what happens when you go over your quota, and how it stacks up against fastFOREX, CurrencyFreaks, Xe, ExchangeRate-API and exchangerate.dev, so you can decide without opening another tab.

One thing up front: I earn a commission if you subscribe through the links here. That doesn't change the numbers — every price and limit below comes from Currencylayer's own pricing and documentation pages, and I'll point out the cases where a competitor is the better pick.

## Currencylayer plans at a glance

All plans include live and historical rates, 256-bit HTTPS encryption, and support. Higher plans unlock fresher updates, more endpoints, and bigger quotas.

| Plan | Price | Requests/month | Update frequency | What it adds | Subscribe |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | 100 | Daily | Live, historical, and currency-list endpoints. USD base only. No commercial use. | [Start with the free plan](https://apilayer.com?fpr=li-5f6bd9) |
| Basic | $14.99/mo | 10,000 | Hourly | Source-currency switching, /convert endpoint, commercial use | [Get Basic](https://apilayer.com?fpr=li-5f6bd9) |
| Enterprise | $59.99/mo | 100,000 | Every 10 minutes | /timeframe queries (up to 365 days), bid/ask spread data | [Get Enterprise](https://apilayer.com?fpr=li-5f6bd9) |
| Enterprise+ | $99.99/mo | 500,000 | Every 60 seconds | /change endpoint (rate-change margins and percentages) | [Get Enterprise+](https://apilayer.com?fpr=li-5f6bd9) |
| Custom | Contact sales | Unlimited | Every 60 seconds | Custom volumes and terms | [Talk to sales](https://apilayer.com?fpr=li-5f6bd9) |

Paying annually saves up to 15% on any paid plan. If you already know you'll keep the service past a year, that discount usually brings Basic down to roughly $13 a month — worth selecting the yearly toggle at checkout.

👉 [Check current Currencylayer pricing and sign up here](https://apilayer.com?fpr=li-5f6bd9)

## What Currencylayer actually gives you

Currencylayer is one of the APILayer products, and it behaves like a classic exchange rate API: you attach an access key as the `access_key` query parameter and hit `https://api.currencylayer.com/{endpoint}`. Rates are returned as currency pairs, generally at the forex midpoint — the value that's most useful for accounting, invoicing, and converter apps, though not what you'd settle an actual FX trade at.

The endpoint list is short and clear:

| Endpoint | Purpose | Minimum plan |
| --- | --- | --- |
| /live | Real-time exchange rates | Free |
| /historical | Rates for a specific past date | Free |
| /list | Supported currency codes and names | Free |
| /convert | Convert an amount between two currencies | Basic |
| /timeframe | Rates across a date range (max 365 days) | Enterprise |
| /change | Rate change margin and percentage | Enterprise+ |

Two details developers regularly trip on:

- **The free plan is USD-base only.** You cannot switch the source currency until Basic. If your app prices in EUR or JPY as the base, start at Basic.
- **Commercial use starts at Basic.** The free tier is for testing and personal projects. Fine for a prototype; not fine for a checkout page.

Uptime is published at 99.9% on average over the trailing 12 months, with a public status page — a small but real signal when you're wiring rates into billing.

## What happens when you exceed your quota

Currencylayer doesn't cut you off at 100%. Overage requests bill automatically so your app keeps running:

- Basic: $0.005996 per extra request
- Enterprise: $0.0023996 per extra request
- Enterprise+: $0.00079992 per extra request

Do the math against your real volume. If you're on Basic and consistently need 15,000 requests, that's 5,000 overages at ~$0.006 = $30/month — more than Enterprise's $59.99 only at much higher overshoot, so watch your dashboard and upgrade rather than bleed overage fees. Note that Enterprise+ has the cheapest per-request overage, which matters if your traffic spikes unpredictably.

## When Currencylayer is the right pick

Three scenarios where it genuinely wins:

1. **You need time-frame or change queries.** /timeframe and /change are the endpoints competitors often gate behind much higher tiers or simply don't offer. If you're building financial reporting or alerting on rate movements, Enterprise or Enterprise+ is purpose-built for it.
2. **You're already in the APILayer ecosystem.** One account dashboard, consistent docs, consistent authentication across their other APIs.
3. **You value transparent overage pricing.** Currencylayer publishes its per-request overage fees openly and keeps serving traffic instead of failing your production calls.

## When a competitor is the better pick

Fairness matters here, so here's where Currencylayer loses on paper — with the actual numbers:

**ExchangeRate-API** is stronger at the low end. It offers 1,500 free requests per month against Currencylayer's 100, and a $10 Pro plan with 30,000 requests versus Currencylayer's $14.99 Basic with 10,000. Its Business plan at $30/month updates every 5 minutes — faster than Currencylayer's $59.99 Enterprise. It also states it doesn't interrupt paid accounts that pass their quota and contacts you first. If your volume is small and budget is tight, start there.

**fastFOREX** is far more generous on volume for the money. From $18/month (the One plan), you get 1,000,000 calls included covering 170+ currencies with 60-second updates — that's 60-second data at one-sixth the price of Currencylayer Enterprise+, which caps at 500,000 requests. Its Extra ($36/mo) and Premium ($54/mo) plans update every 30 seconds and every second. The catch: matrix and many-to-one endpoints count one call per currency pair returned, and its /time-series is daily-only, with hourly/minute granularity on separate FX endpoints. If you need sheer call volume on a budget, fastFOREX wins.

**CurrencyFreaks** has the best free offer for prototypes: its Open Rates API gives daily rates for major currencies with no signup, no API key, and no request quota (170 currencies, blended from 127 official sources including 118 central banks), plus history back to 1948 on the free tier. Paid plans start at $9.99/month for 15,000 hourly-updated calls, $99.99 for 550,000 calls at 60-second updates, and 1,000+ currencies including 861 crypto and 4 metals on paid tiers. It also has no per-second or per-day throttle — only a monthly quota.

**exchangerate.dev** gives 5,000 free requests per month (at 10 requests/minute), with live rates delayed 15 minutes on the free tier and real-time on paid. Coverage is smaller — about 143–144 currencies — but daily history for EUR/USD goes back to January 4, 1999, which is deeper than Currencylayer offers. The free tier requires a visible attribution link near the rates.

**Xe** is the enterprise heavyweight, priced accordingly: $599/year for just 10,000 requests/day-updated on the Core plan, up to $4,499/year for 150,000 requests at 15-minute frequency. You're paying for the 30-year brand, SOC 2 report, 220+ currencies including metals and cryptos, official central bank rates, and SAP/Oracle/Dynamics integrations. If you're a Fortune 500 treasury system, Xe makes sense; for a startup, it's overkill.

## A quick decision shortcut

- Prototype or personal project, daily data is fine → **Currencylayer Free** or CurrencyFreaks Open Rates
- Small commercial app, ≤30,000 calls/month → **ExchangeRate-API Pro ($10)** or Currencylayer Basic ($14.99, hourly)
- High call volume, need fresh rates → **fastFOREX** (1M calls at 60-second updates from $18)
- Time-frame/change queries, financial reporting → **Currencylayer Enterprise or Enterprise+**
- Enterprise systems, compliance, central bank rates → **Xe**

## Realistic expectations before you subscribe

Three honest caveats about Currencylayer:

- The **free plan is nearly useless for anything real** — 100 requests/month, daily updates, USD-only. Treat it purely as an integration test.
- **Bid/ask spread data only arrives at Enterprise ($59.99)**. If you need buy/sell rates, budget accordingly.
- **Update frequency is the real tier boundary.** Hourly rates are fine for invoicing and catalogue pricing. They are not fine for a trading dashboard — that's what Enterprise+ or a competitor like fastFOREX Premium is for.

## How to get started

The flow takes minutes: sign up, grab your access key from the dashboard, and make your first request:


https://api.currencylayer.com/live?access_key=YOUR_ACCESS_KEY


If you want to test with a live EUR conversion before committing to anything:

👉 [Create your Currencylayer account here](https://apilayer.com?fpr=li-5f6bd9)

And one more time on pricing: select **annual billing** at checkout to save up to 15%, and check the overage table above against your projected monthly calls before picking a tier. The most common mistake is under-provisioning on Basic and paying more in overage fees than an Enterprise upgrade would have cost.
