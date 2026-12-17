# Awesome-Payment-Analytics

# Top Payment Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Revenue Attribution, Subscription Metrics & Self-Hosted Payment Intelligence*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Analytics**. These tools turn raw transaction data into revenue intelligence—MRR, churn, LTV, authorization rates, and cost breakdowns—so finance and product teams can see what's working and where money is leaking.

**Examples** include Stripe Analytics, Baremetrics, ChartMogul, ProfitWell, Pagos, Reveal, Adyen Insights, Checkout.com Analytics, Razorpay Analytics, Chargebee Receivables, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **Talivia**—a MIT-licensed, self-hosted revenue-first analytics platform connecting web analytics, session replay, and customer revenue from Stripe, LemonSqueezy, Polar, Dodo, Yolfi, and a Manual Payment API . **BillingWatch** provides real-time Stripe webhook anomaly detection (duplicate charges, revenue drops, fraud spikes) as a self-hosted Baremetrics/ProfitWell monitoring alternative . **CHURNLENS** and **Subscription Analytics for Claude Code** offer self-hosted MRR/churn/LTV computation without a SaaS bill. The gap versus SaaS is **network-level intelligence**: Pagos connects directly to card networks for BIN data , and Checkout.com's analytics are bundled into its processing relationship . Open-source gives you your own data; commercial platforms give you cross-merchant benchmarks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Analytics](https://stripe.com/)**  
  Built-in analytics within the Stripe Dashboard covering revenue, payments, subscriptions, and authorization rates. **Authorization Boost** analytics surface optimization opportunities—Adaptive Acceptance, network tokens, and Card Account Updater . **Best for**: Stripe merchants wanting embedded analytics without a separate tool.

- **[Baremetrics](https://baremetrics.com/)**  
  Subscription analytics for Stripe, Braintree, and other processors—MRR, churn, LTV, and cohort analysis. Positioned as the benchmark for SaaS metrics dashboards. **Best for**: SaaS companies wanting turnkey subscription metrics from payment data.

- **[ChartMogul](https://chartmogul.com/)**  
  Subscription analytics and revenue reporting platform. **Critical caveat**: As one open-source alternative notes, "ChartMogul is a database with a subscription"—the underlying tables are ordinary entities and relationships; what you pay for is the layer on top that lets non-SQL users access them . **Best for**: teams wanting subscription analytics with a polished UI for non-technical stakeholders.

- **[ProfitWell (Paddle)](https://paddle.com/profitwell-metrics)**  
  **Free subscription revenue reporting**—MRR, churn, upgrades, lifetime value—reading from Stripe, Braintree, Chargebee, Recurly, Zuora, Maxio, Recharge, and Paddle Billing . **Strength**: subscription analytics depth (churn breakdowns, cohorts, LTV) at zero cost . **Limitation**: does not list costs or profit/margin . **Best for**: SaaS companies wanting free, mature subscription metrics without cost analysis.

- **[Pagos](https://www.pagos.com/)**  
  Payment intelligence platform with **direct-to-network BIN data** solution. **MCP Server** (open-source) makes BIN data queryable through AI agents and clients—marking a step toward AI-native payments intelligence . **Best for**: teams wanting network-level BIN data and payment optimization intelligence.

- **[Adyen Insights](https://www.adyen.com/)**  
  Analytics within Adyen's unified commerce platform—authorization rates, transaction detail, and settlement reporting. **RevenueAccelerate** connects directly to card schemes for transaction data . **Best for**: Adyen merchants wanting analytics bundled with processing.

- **[Checkout.com Analytics](https://www.checkout.com/)**  
  Merchant dashboard reporting authorization rates, transaction detail, and **Interchange++ cost breakdowns** showing card-scheme, processor, and interchange costs separately rather than a blended rate. **Bundled into the processing relationship**—not sold as a standalone analytics product . **Best for**: Checkout.com merchants wanting transparent Interchange++ cost reporting alongside processing.

- **[Razorpay Analytics](https://razorpay.com/)**  
  Analytics within Razorpay's dashboard covering payments, settlements, and business metrics. **TruRays** (WordPress plugin) extends Razorpay with server-side Meta CAPI conversion tracking and payment attribution . **Best for**: businesses operating in India and Southeast Asia.

- **[Chargebee Receivables](https://www.chargebee.com/)**  
  Accounts receivable and payment analytics within Chargebee's subscription management platform. **Financial Operations Automation** (open-source) integrates Chargebee with Stripe for real-time MRR/ARR/churn dashboards and automated reconciliation . **Best for**: Chargebee customers wanting receivables visibility alongside subscription billing.

## Open-Source GitHub Projects

- **[Talivia](https://github.com/talivia-group/talivia)**  
  MIT-licensed, **self-hosted revenue-first analytics** platform combining core web analytics, **Session Replay**, website collaborators, shared analytics, import/export, and **customer revenue from Stripe, LemonSqueezy, Polar, Dodo, Yolfi, or Manual Payment API** . Retains **subscription lifecycle, refunds, disputes, and first-/last-touch attribution** . PostgreSQL + Node.js deployment via Docker Compose; `APP_SECRET` signs sessions and encrypts saved provider credentials . **Agent Kit** for Codex, Claude Code, ChatGPT, and MCP clients helps install tracking, verify events, and connect visits to payment attribution . **Best for**: founders wanting self-hosted revenue analytics with payment attribution and no SaaS bill.

- **[BillingWatch](https://github.com/)**  
  MIT-licensed, **self-hosted Stripe webhook anomaly detector** positioned as a Baremetrics/ProfitWell monitoring alternative. **7 real-time detectors**: duplicate charges, revenue drop, fraud spike, silent subscription lapse, dunning failure, refund surge, and trial conversion drop—detected and alerted in seconds . FastAPI backend, Docker-ready; no cloud subscription, no SaaS fees, no data leaving your server . **Best for**: Stripe merchants wanting real-time revenue anomaly alerts without a monitoring SaaS.

- **[CHURNLENS](https://github.com/cognis-digital/churnlens)**  
  Self-hosted **SaaS metrics** tool computing **MRR, churn, and LTV from Stripe or CSV** . Built in the spirit of **Baremetrics**, re-framed as single-purpose, scriptable, CI-friendly, and **MCP-native** for AI agents . **Critical caveat**: Source-available under **Cognis Open Collaboration License (COCL) v1.0**—free for personal, internal-evaluation, research, and educational use; **commercial/production use requires a license** . **Best for**: internal evaluation of self-hosted subscription metrics; not free for commercial production.

- **[Subscription Analytics for Claude Code](https://github.com/Enterprise-DNA-OS/subscription-analytics-for-claude-code)**  
  MIT-licensed **Postgres database + agent commands** that does the job ChartMogul does, without a web front end. Data sits in plain Postgres tables you own—no export, no lock-in, no seats/tiers/add-ons . Runs in Claude Code, Codex, OpenCode, or Cursor; ask in plain language and it writes/runs the query . **Honest trade-off**: no phone app, no screen to look at all day—"if you need the answers more than the screens, this is cheaper, faster and yours" . **Best for**: small teams already using coding agents who want subscription metrics without a dashboard.

- **[OpenProfit](https://openprofit.dev/)**  
  MIT-licensed, **free to self-host** (one Docker container) revenue and **cost** tracking. **Revenue sources**: Stripe, Polar, Paddle, Lemon Squeezy, RevenueCat (App Store, Google Play) . **Costs**: 14 providers from OpenAI to MongoDB Atlas, plus flat costs; maps costs to products for **per-product profit and margin** . **Pricing**: free under $2,500 MRR, then $19 or $49/month hosted; self-host free . **Where ProfitWell is stronger**: subscription analytics depth (churn breakdowns, cohorts, LTV) and billing system coverage . **Where OpenProfit is different**: costs come in automatically, profit per product, self-hostable . **Best for**: indie hackers and small SaaS teams wanting profit visibility alongside revenue.

- **[Financial Operations Automation](https://github.com/oigwebuike/financial-operations-automation)**  
  MIT-licensed dashboard integrating **Stripe and Chargebee** with real-time MRR/ARR/churn/LTV metrics, failed payment monitoring, and automated reconciliation. Claims **25–40% improvement in failed payment recovery**, **20–35% reduction in churn**, and **50–70% reduction in manual tasks** . Streamlit or Flask dashboard, Docker/Heroku/Railway deployment . **Best for**: SaaS companies on Stripe + Chargebee wanting automation and analytics in one project.

- **[PandaPayLens](https://github.com/ratomirjovanovic/PandaPayLens)**  
  Source-available (Elastic License 2.0) **payment error decoder and transaction flow visualizer** for Stripe, Adyen, payabl., and 45 of 47 roadmap providers. **Deterministic findings**—no AI in the diagnostic path; explainable rules with evidence, confidence, and limitations . **Privacy by design**: analysis in Web Worker, CSP blocking other origins, nothing stored, sensitive fields hidden . **CLI and library** run offline in Node.js; exit codes for CI gates . **Best for**: developers debugging payment integrations who want local, deterministic analysis without sending logs to a SaaS.

### Additional Strong Open-Source Options

- **Revenue Dashboards (GitHub topic)** — Community projects including a **self-hosted passive income dashboard aggregating Stripe + affiliates** with an MCP for AI revenue reading (free Baremetrics alternative for indie hackers) and a **self-hosted read-only MRR dashboard** for Stripe, Paddle, Lemon Squeezy, Polar, RevenueCat, Chargebee, Dodo, Gumroad, Adapty, Superwall, App Store Connect, and Google Play running on Cloudflare Workers .
- **Socketkit** — Free open-source alternative to **ChartMogul, SensorTower, Google Analytics, and Mixpanel** (249 stars) .

**Frameworks for building custom systems**: For **revenue-first analytics with payment attribution and session replay**, **Talivia** is the most complete open-source option—MIT-licensed, self-hosted, connecting web analytics to Stripe/LemonSqueezy/Polar revenue . For **real-time revenue anomaly detection**, **BillingWatch** provides 7 Stripe webhook detectors as a Baremetrics/ProfitWell monitoring alternative . For **subscription metrics without a dashboard**, **Subscription Analytics for Claude Code** puts MRR/churn/LTV in Postgres tables your coding agent queries directly . For **profit and cost visibility**, **OpenProfit** maps AI/hosting costs to products for per-product margin . For **payment debugging**, **PandaPayLens** decodes errors and visualizes transaction flows locally . **No open-source project matches Pagos's direct-to-network BIN data** or Checkout.com's Interchange++ cost breakdowns bundled into processing.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Payment analytics vs. payment processing are distinct**: Checkout.com and Adyen analytics are **bundled into the processing relationship**—not standalone products . Open-source tools like Talivia and BillingWatch read from **your payment processor's data**; they do not process payments themselves.
- **Network intelligence is the moat**: Pagos connects **directly to card networks** for BIN data . Checkout.com and Adyen bundle analytics with processing. Open-source tools analyze **your own transaction data**—they do not provide cross-merchant benchmarks or network-level signals.
- **Licensing varies significantly**: **Talivia**, **BillingWatch**, **Subscription Analytics for Claude Code**, and **OpenProfit** are MIT . **CHURNLENS** is source-available under COCL v1.0—**commercial/production use requires a license** . **PandaPayLens** is Elastic License 2.0 (free to use, but hosted/managed service requires permission) .
- **ProfitWell Metrics is free but narrow**: It provides subscription analytics depth (churn breakdowns, cohorts, LTV) at zero cost but does not list costs or profit/margin . OpenProfit addresses costs and per-product margin but has less subscription analytics depth . Using both is a valid pattern .

---

**Made for payment analysts, finance teams, and developers evaluating payment analytics and revenue intelligence infrastructure.**  
Let's be honest about the gap between open-source transaction analysis and commercial network intelligence.
