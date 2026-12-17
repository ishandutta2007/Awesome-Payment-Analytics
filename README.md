# Awesome-Payment-Analytics

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Payment Analytics Banner" width="100%" />
</p>

<p align="center">
  <!-- Left badges -->
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <!-- Right badge -->
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **payment analytics & revenue intelligence market** is estimated at **$8–12B globally** (2024), growing at ~18% CAGR driven by subscription economy expansion, usage-based billing adoption, and regulatory pressure for revenue transparency. The sector is **moderately concentrated**: the top 5 SaaS platforms (Stripe, Baremetrics, ChartMogul, ProfitWell/Paddle, Chargebee) capture ~60% of mid-market SaaS revenue, while a long tail of specialized tools (Pagos, Adyen, Checkout.com, Razorpay) serve processor-specific niches. **No single winner-take-all** exists—open-source alternatives (Talivia, OpenMeter, Meteroid) are gaining traction for self-hosted, cost-sensitive, and data-sovereignty use cases.

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects starting tier for standard plans; free tier limits reflect forever-free plans (not trials).*

| Product | Description | Starting Price | Free Tier | Company Size (Valuation/Revenue) |
|---------|-------------|----------------|-----------|----------------------------------|
| **[Stripe Analytics](https://stripe.com/)** | Built-in analytics within Stripe Dashboard covering revenue, payments, subscriptions, and authorization rates. **Authorization Boost** surfaces optimization opportunities—Adaptive Acceptance, network tokens, Card Account Updater. | **Included** with Stripe processing (2.9% + $0.30/txn) | **Forever free** — full analytics dashboard included with Stripe account; no seat limits | **$50B+ valuation** (2024); ~$14B revenue |
| **[Adyen Insights](https://www.adyen.com/)** | Analytics within Adyen's unified commerce platform—authorization rates, transaction detail, settlement reporting. **RevenueAccelerate** connects directly to card schemes for transaction data. | **Included** with Adyen processing (Interchange++ pricing, ~€0.11 + scheme fees/txn) | **Forever free** — analytics bundled for all Adyen merchants; no separate tier | **€40B+ market cap** (Euronext: ADYEN); ~€1.3B revenue |
| **[Checkout.com Analytics](https://www.checkout.com/)** | Merchant dashboard with authorization rates, transaction detail, and **Interchange++ cost breakdowns** (card-scheme, processor, interchange shown separately). Bundled into processing relationship. | **Included** with Checkout.com processing (custom Interchange++ rates) | **Forever free** — analytics included for all merchants on platform | **$40B valuation** (2021 peak); ~$1B+ revenue |
| **[Chargebee Receivables](https://www.chargebee.com/)** | Accounts receivable & payment analytics within Chargebee's subscription management platform. **Financial Operations Automation** (open-source) integrates Stripe for real-time MRR/ARR/churn dashboards. | **$599/mo** (Scale plan, includes Receivables) | **14-day trial only** — no forever-free tier for Receivables module | **$3.5B valuation** (2022); ~$200M+ ARR |
| **[Baremetrics](https://baremetrics.com/)** | Subscription analytics for Stripe, Braintree, others—MRR, churn, LTV, cohort analysis. Benchmark for SaaS metrics dashboards. | **$129/mo** (Metrics plan, up to $50k MRR) | **14-day trial only** — no forever-free plan | **$50M+ ARR** (est.); ~$100M+ valuation |
| **[ChartMogul](https://chartmogul.com/)** | Subscription analytics & revenue reporting. "ChartMogul is a database with a subscription"—polished UI for non-SQL users over standard entities. | **$150/mo** (Startup plan, up to $10k MRR) | **Free forever** — up to **$10k MRR** tracked, 1 seat, basic cohorts | **$50M+ ARR** (est.); bootstrapped, profitable |
| **[ProfitWell (Paddle)](https://paddle.com/profitwell-metrics)** | **Free subscription revenue reporting**—MRR, churn, upgrades, LTV from Stripe, Braintree, Chargebee, Recurly, Zuora, Maxio, Recharge, Paddle. No cost/profit analysis. | **Free** (Metrics); **$1k+/mo** (Retain/Price Intelligently) | **Forever free** — **unlimited MRR tracking**, all core metrics, unlimited seats | **Acquired by Paddle for $200M** (2022); Paddle ~$1.4B valuation |
| **[Pagos](https://www.pagos.com/)** | Payment intelligence with **direct-to-network BIN data**. **MCP Server** (open-source) makes BIN data queryable via AI agents. | **Custom/usage-based** — starts ~**$500/mo** for BIN data access | **30-day trial** — limited BIN lookups; no forever-free tier | **$50M+ valuation** (est.); Series A backed |
| **[Razorpay Analytics](https://razorpay.com/)** | Analytics within Razorpay dashboard covering payments, settlements, business metrics. **TruRays** (WP plugin) extends with Meta CAPI conversion tracking. | **Included** with Razorpay processing (2% + ₹3/txn domestic) | **Forever free** — analytics bundled for all Razorpay merchants | **$7.5B valuation** (2021); ~$500M+ revenue |

---

## 💻 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| Project | GitHub_Stars | Description | License | Best For |
|---------|-------|-------------|---------|----------|
| **[Talivia](https://github.com/talivia-group/talivia)** [![Stars](https://img.shields.io/github/stars/talivia-group/talivia?style=social)](https://github.com/talivia-group/talivia/stargazers) | ![Stars](https://img.shields.io/github/stars/talivia-group/talivia?style=flat-square&color=white) | MIT-licensed, **self-hosted revenue-first analytics** combining web analytics, **Session Replay**, website collaborators, shared analytics, import/export, and **customer revenue from Stripe, LemonSqueezy, Polar, Dodo, Yolfi, or Manual Payment API**. Retains subscription lifecycle, refunds, disputes, first/last-touch attribution. PostgreSQL + Node.js via Docker Compose. **Agent Kit** for Codex, Claude Code, ChatGPT, MCP clients. | MIT | Founders wanting self-hosted revenue analytics with payment attribution & no SaaS bill |
| **[OpenMeter](https://github.com/openmeterio/openmeter)** [![Stars](https://img.shields.io/github/stars/openmeterio/openmeter?style=social)](https://github.com/openmeterio/openmeter/stargazers) | ![Stars](https://img.shields.io/github/stars/openmeterio/openmeter?style=flat-square&color=white) | **Metering & Billing for AI, API & DevOps** — collect/aggregate millions of usage events in real-time, enable usage-based billing. Cloud-native, Kafka-based, Prometheus-compatible. | Apache-2.0 | Teams building usage-based billing & metering for AI/API products |
| **[Meteroid](https://github.com/meteroid-oss/meteroid)** [![Stars](https://img.shields.io/github/stars/meteroid-oss/meteroid?style=social)](https://github.com/meteroid-oss/meteroid/stargazers) | ![Stars](https://img.shields.io/github/stars/meteroid-oss/meteroid?style=flat-square&color=white) | Open-source **billing platform** for usage-based, subscription & hybrid pricing: metering, plans, credits, quotes, invoicing, payments. Self-host or use Meteroid Cloud. | MIT | Companies needing full billing stack (metering → invoicing) self-hosted |
| **[Pulse](https://github.com/mike-paper/pulse)** [![Stars](https://img.shields.io/github/stars/mike-paper/pulse?style=social)](https://github.com/mike-paper/pulse/stargazers) | ![Stars](https://img.shields.io/github/stars/mike-paper/pulse?style=flat-square&color=white) | **Open source SaaS metrics** (built by Paper) — MRR, churn, LTV, cohorts from Stripe. Clean, developer-friendly. | MIT | Developers wanting lightweight, code-first SaaS metrics |
| **[Socketkit](https://github.com/anonrig/socketkit)** [![Stars](https://img.shields.io/github/stars/anonrig/socketkit?style=social)](https://github.com/anonrig/socketkit/stargazers) | ![Stars](https://img.shields.io/github/stars/anonrig/socketkit?style=flat-square&color=white) | Free open-source alternative to **ChartMogul, SensorTower, Google Analytics, Mixpanel** — product analytics + subscription metrics in one. | MIT | Teams replacing multiple analytics tools with one self-hosted platform |
| **[PandaPayLens](https://github.com/ratomirjovanovic/PandaPayLens)** [![Stars](https://img.shields.io/github/stars/ratomirjovanovic/PandaPayLens?style=social)](https://github.com/ratomirjovanovic/PandaPayLens/stargazers) | ![Stars](https://img.shields.io/github/stars/ratomirjovanovic/PandaPayLens?style=flat-square&color=white) | **Payment error decoder & transaction flow visualizer** for Stripe, Adyen, payabl., 45+ providers. Deterministic findings (no AI), explainable rules with evidence, confidence, limitations. Privacy-first: Web Worker, CSP, nothing stored. CLI + library for CI gates. | Elastic-2.0 | Developers debugging payment integrations locally without sending logs to SaaS |
| **[BillingWatch](https://github.com/rmbell09-lang/BillingWatch)** [![Stars](https://img.shields.io/github/stars/rmbell09-lang/BillingWatch?style=social)](https://github.com/rmbell09-lang/BillingWatch/stargazers) | ![Stars](https://img.shields.io/github/stars/rmbell09-lang/BillingWatch?style=flat-square&color=white) | **Self-hosted Stripe webhook anomaly detector** — 7 real-time detectors: duplicate charges, revenue drop, fraud spike, silent subscription lapse, dunning failure, refund surge, trial conversion drop. FastAPI, Docker-ready, no cloud sub, no data leaves your server. | MIT | Stripe merchants wanting real-time revenue anomaly alerts without monitoring SaaS |
| **[CHURNLENS](https://github.com/cognis-digital/churnlens)** [![Stars](https://img.shields.io/github/stars/cognis-digital/churnlens?style=social)](https://github.com/cognis-digital/churnlens/stargazers) | ![Stars](https://img.shields.io/github/stars/cognis-digital/churnlens?style=flat-square&color=white) | Self-hosted **SaaS metrics** computing **MRR, churn, LTV from Stripe or CSV**. MCP-native for AI agents. **Caveat**: Source-available under **COCL v1.0** — free for personal/eval/research/education; **commercial/production use requires license**. | COCL v1.0 | Internal evaluation of self-hosted subscription metrics (not free for commercial prod) |
| **[Subscription Analytics for Claude Code](https://github.com/Enterprise-DNA-OS/subscription-analytics-for-claude-code)** [![Stars](https://img.shields.io/github/stars/Enterprise-DNA-OS/subscription-analytics-for-claude-code?style=social)](https://github.com/Enterprise-DNA-OS/subscription-analytics-for-claude-code/stargazers) | ![Stars](https://img.shields.io/github/stars/Enterprise-DNA-OS/subscription-analytics-for-claude-code?style=flat-square&color=white) | MIT-licensed **Postgres DB + agent commands** doing ChartMogul's job without web frontend. Data in plain Postgres tables you own — no export, no lock-in, no seats/tiers. Runs in Claude Code, Codex, OpenCode, Cursor. | MIT | Small teams using coding agents who want subscription metrics without a dashboard |
| **[OpenProfit](https://github.com/lobbystack/openprofit)** [![Stars](https://img.shields.io/github/stars/lobbystack/openprofit?style=social)](https://github.com/lobbystack/openprofit/stargazers) | ![Stars](https://img.shields.io/github/stars/lobbystack/openprofit?style=flat-square&color=white) | MIT-licensed, **free to self-host** (one Docker container) revenue & **cost** tracking. Revenue: Stripe, Polar, Paddle, Lemon Squeezy, RevenueCat. Costs: 14 providers (OpenAI → MongoDB Atlas) + flat costs; maps to products for **per-product profit/margin**. Free <$2.5k MRR, then $19/$49/mo hosted; self-host free. | MIT | Indie hackers & small SaaS teams wanting profit visibility alongside revenue |
| **[Financial Operations Automation](https://github.com/oigwebuike/financial-operations-automation)** [![Stars](https://img.shields.io/github/stars/oigwebuike/financial-operations-automation?style=social)](https://github.com/oigwebuike/financial-operations-automation/stargazers) | ![Stars](https://img.shields.io/github/stars/oigwebuike/financial-operations-automation?style=flat-square&color=white) | MIT-licensed dashboard integrating **Stripe & Chargebee** with real-time MRR/ARR/churn/LTV, failed payment monitoring, automated reconciliation. Claims 25–40% failed payment recovery improvement, 20–35% churn reduction, 50–70% manual task reduction. Streamlit/Flask, Docker/Heroku/Railway. | MIT | SaaS companies on Stripe + Chargebee wanting automation + analytics in one project |

### 🎯 Additional Strong Open-Source Options

- **Revenue Dashboards (GitHub topic)** — Community projects including a **self-hosted passive income dashboard** aggregating Stripe + affiliates with MCP for AI revenue reading (free Baremetrics alternative for indie hackers) and a **self-hosted read-only MRR dashboard** for Stripe, Paddle, Lemon Squeezy, Polar, RevenueCat, Chargebee, Dodo, Gumroad, Adapty, Superwall, App Store Connect, Google Play running on Cloudflare Workers.

---

## 🛠 Frameworks for Building Custom Systems

| Need | Recommended Project | Why |
|------|---------------------|-----|
| **Revenue-first analytics + payment attribution + session replay** | **[Talivia](https://github.com/talivia-group/talivia)** | Most complete OSS option — MIT, self-hosted, connects web analytics → Stripe/LemonSqueezy/Polar revenue |
| **Real-time revenue anomaly detection** | **[BillingWatch](https://github.com/rmbell09-lang/BillingWatch)** | 7 Stripe webhook detectors as Baremetrics/ProfitWell monitoring alternative |
| **Subscription metrics without a dashboard** | **[Subscription Analytics for Claude Code](https://github.com/Enterprise-DNA-OS/subscription-analytics-for-claude-code)** | MRR/churn/LTV in Postgres tables your coding agent queries directly |
| **Profit & cost visibility** | **[OpenProfit](https://github.com/lobbystack/openprofit)** | Maps AI/hosting costs to products for per-product margin |
| **Payment debugging** | **[PandaPayLens](https://github.com/ratomirjovanovic/PandaPayLens)** | Decodes errors & visualizes transaction flows locally, deterministic, privacy-first |

> ⚠️ **No open-source project matches Pagos's direct-to-network BIN data** or Checkout.com's Interchange++ cost breakdowns bundled into processing.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, SaaS vs. open-source, pricing, free tier, company size (for SaaS), GitHub_Stars (for OSS).
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚖️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Payment analytics vs. payment processing are distinct**: Checkout.com and Adyen analytics are **bundled into the processing relationship** — not standalone products. Open-source tools like Talivia and BillingWatch read from **your payment processor's data**; they do not process payments themselves.
- **Network intelligence is the moat**: Pagos connects **directly to card networks** for BIN data. Checkout.com and Adyen bundle analytics with processing. Open-source tools analyze **your own transaction data** — they do not provide cross-merchant benchmarks or network-level signals.
- **Licensing varies significantly**: **Talivia**, **BillingWatch**, **Subscription Analytics for Claude Code**, **OpenProfit**, **Pulse**, **OpenMeter**, **Meteroid**, **Socketkit**, **Financial Operations Automation** are MIT. **CHURNLENS** is source-available under COCL v1.0 — **commercial/production use requires a license**. **PandaPayLens** is Elastic License 2.0 (free to use, but hosted/managed service requires permission).
- **ProfitWell Metrics is free but narrow**: Provides subscription analytics depth (churn breakdowns, cohorts, LTV) at zero cost but does not list costs or profit/margin. OpenProfit addresses costs and per-product margin but has less subscription analytics depth. Using both is a valid pattern.

---

## ❤️ Support

If this curated list helped you discover the right payment analytics tool, **please consider:**

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 📢 **Sharing** with your team or network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list updated and comprehensive! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Payment-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Payment-Analytics&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Payment-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Payment-Analytics&type=date&legend=top-left)

---

<p align="center">
  <em>Made for payment analysts, finance teams, and developers evaluating payment analytics and revenue intelligence infrastructure.</em><br>
  <em>Let's be honest about the gap between open-source transaction analysis and commercial network intelligence.</em>
</p>
