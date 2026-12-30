# 2027 B2B AI & SaaS Pricing, Free-Tier & GEO Readiness Dataset (1,401 Tools)

> **Instant Full Download ($199)**: [**Buy Full 1,401-Tool CSV + JSON on Gumroad**](https://9062378722276.gumroad.com/l/2027-b2b-ai-saas-pricing-benchmark-dataset-1401) | **Enterprise Invoice ($199 / $499)**: [support@useaitools.me](mailto:support@useaitools.me) | **Publisher**: [UseAITools.me Research](https://useaitools.me/)

Structured competitive pricing, free-tier availability, SAML/SSO enterprise gating, and Generative Engine Optimization (`/llms.txt` & AI SearchBot `robots.txt`) dataset covering **1,401 verified B2B AI tools, MCP servers, LLM APIs, and SaaS platforms** for VC market diligence, FinOps procurement benchmarking, and SaaS pricing research.

- **Free Public Evaluation Sample (In This Repo)**: [`b2b_ai_pricing_benchmark_2027_sample100.csv`](./b2b_ai_pricing_benchmark_2027_sample100.csv) (**100 full-schema rows** stratified across all 12 B2B software categories)
- **Full Commercial Dataset Release (`v2027.Q1`)**: **1,401 verified records** (815 multi-tier pricing matrix teardowns, 1,068 explicit USD rate-card entries) in clean `CSV` + `JSON` formats -> [**Instant Download ($199)**](https://9062378722276.gumroad.com/l/2027-b2b-ai-saas-pricing-benchmark-dataset-1401)

---

## Commercial Licensing & Instant Procurement

Built for **Venture Capital research analysts, Enterprise FinOps leads, and B2B SaaS product/pricing teams** who need clean, SQL/Pandas-ready rate cards without scraping 1,000+ JavaScript pricing pages by hand.

| License Tier | Price (USD) | Deliverables & Scope | Checkout & Settlement |
|---|---:|---|---|
| **Single-Release Commercial Snapshot** | **$199** | Full **1,401-row** `b2b_ai_pricing_benchmark_2027_full.csv` + `.json` + Data Dictionary for internal VC diligence, FinOps benchmarking, and competitive analysis | [**Buy Instant Download ($199 on Gumroad)**](https://9062378722276.gumroad.com/l/2027-b2b-ai-saas-pricing-benchmark-dataset-1401) or B2B Invoice via [support@useaitools.me](mailto:support@useaitools.me) |
| **Enterprise Team Quarterly Feed (4 Drops)** | **$499** | Full `v2027.Q1` dataset immediately + **4 quarterly refreshed releases** over 12 months, organization-wide seat license, and priority vendor cohort additions (up to 50 requested domains/quarter) | Corporate B2B Invoice (Airwallex US ACH / Wire / Card) via [support@useaitools.me](mailto:support@useaitools.me) |

### How to Order via Corporate B2B Invoice (US ACH / International Wire)
Email **[support@useaitools.me](mailto:support@useaitools.me)** with your company billing details and selected tier (**`$199 Single-Release Snapshot`** or **`$499 Enterprise Quarterly Feed`**). We issue a formal corporate tax invoice via Airwallex (US ACH / Wire / Corporate Card) and deliver the full `CSV` + `JSON` archive upon settlement.

---

## Dataset Coverage Summary (`n = 1,401` Verified B2B Tools)

| B2B Software Category | Verified Tools |
|---|---:|
| AI Coding & Developer Tools | 268 |
| Voice, Video & Multimodal B2B | 261 |
| Cybersecurity, IAM & Compliance | 172 |
| LLM APIs, Agent Infra & MCP | 171 |
| Workflow Automation & B2B Productivity | 149 |
| Finance, FinOps, Legal & HR Ops | 84 |
| Data, Databases & Cloud Analytics | 82 |
| SEO, GEO & Content Operations | 66 |
| Design, Creative & Product Ops | 64 |
| Web Scraping, Proxies & Data Collection | 57 |
| Customer Support & CX Automation | 14 |
| Sales, CRM & Outbound GTM | 13 |
| **Total Verified B2B Records** | **1,401** |

### Key Aggregate Signals
- **Multi-Tier Pricing Matrix Teardowns**: **815** tools include granular tier-by-tier rate breakdowns (`pricing_tiers_summary`).
- **Free Plan or Open-Source Self-Hosted Availability**: **1,103 / 1,401** (78.7%).
- **Explicit USD Rate-Card Coverage**: **1,068 / 1,401** (76.2%).

---

## Schema Dictionary (16 Normalized Columns)

| Column | Type | Description |
|---|---|---|
| `tool_slug` | `string` | Unique normalized identifier matching the UseAITools.me teardown slug |
| `tool_name` | `string` | Official B2B AI product or platform name |
| `vendor_domain` | `string` | Canonical vendor root domain (stripped of `www.` and tracking parameters) |
| `category` | `string` | Standardized 12-category B2B software taxonomy |
| `pricing_model` | `string` | `Freemium`, `Subscription (Tiered / Seat)`, `Usage-Based / Pay-As-You-Go`, `Hybrid Seat + Usage / Credits`, `Open-Source + Managed Cloud`, or `Enterprise Custom Quote` |
| `starting_price` | `string` | Verified entry commercial price or `$0 (Open-Source Self-Hosted)` |
| `starting_price_usd_monthly` | `number / null` | Numeric USD monthly/seat base figure where applicable for instant SQL/Pandas aggregation |
| `free_tier` | `string` | `Yes - Free Plan`, `Yes - Open-Source Self-Hosted`, `Free Trial / Sandbox Credits`, or `No - Paid or Demo Only` |
| `documented_tiers_count` | `integer` | Count of verified pricing tiers captured in our rate-card audit |
| `pricing_tiers_summary` | `string` | Pipe-delimited breakdown of documented plan names and rates |
| `enterprise_sso_or_custom_gate` | `string` | `Yes` if SAML/SSO/SCIM or custom contract gating is present on top tiers |
| `geo_llms_txt_status` | `string` | Live `/llms.txt` verification status from UseAITools.me HTTP benchmarks |
| `ai_searchbot_robots_policy` | `string` | `robots.txt` policy toward `OAI-SearchBot`, `Claude-SearchBot`, and `PerplexityBot` |
| `official_website_url` | `string` | Direct canonical HTTPS vendor URL (zero affiliate redirects or UTM tags) |
| `source_url` | `string` | Live UseAITools.me verification & TCO review URL |
| `last_verified_date` | `date` | ISO-8601 verification date (`YYYY-MM-DD`) |

---

## Sample Preview (First 8 Rows of `sample100.csv`)

| Tool | Domain | Category | Model | Starting Price | Free Tier | Tiers |
|---|---|---|---|---|---|---:|
| **Amplitude** | `amplitude.com` | Data, Databases & Cloud Analytics | Freemium | `Custom (~$40k-$64k+/yr avg)` | Yes - Free Plan | 4 |
| **Auth0** | `auth0.com` | Cybersecurity, IAM & Compliance | Freemium | `From $35 / $240 mo (500 MAU)` | Yes - Free Plan | 4 |
| **Brex** | `brex.com` | Finance, FinOps, Legal & HR Ops | Freemium | `$12 / user / mo` | Yes - Free Plan | 4 |
| **Claude Code** | `claude.com` | AI Coding & Developer Tools | Usage-Based / Pay-As-You-Go | `$20 / mo ($17 ann)` | No - Paid or Demo Only | 4 |
| **Copy.ai** | `copy.ai` | Sales, CRM & Outbound GTM | Usage-Based / Pay-As-You-Go | `$24/mo annual` | No - Paid or Demo Only | 4 |
| **Linear** | `linear.app` | Workflow Automation & B2B Productivity | Freemium | `$10 / u / mo ($12 mo)` | Yes - Free Plan | 4 |
| **OpenAI Codex** | `openai.com` | LLM APIs, Agent Infra & MCP | Open-Source + Managed Cloud | `$20 - $25 / user / mo` | Yes - Open-Source Self-Hosted | 4 |
| **Perplexity AI** | `perplexity.ai` | Web Scraping, Proxies & Data Collection | Hybrid Seat + Usage / Credits | `$5/1k + Tokens` | Yes - Free Plan | 4 |

---

## Quick Start (Python Pandas / DuckDB)

```python
import pandas as pd

df = pd.read_csv("b2b_ai_pricing_benchmark_2027_sample100.csv")
print(df.groupby("category")[["starting_price_usd_monthly", "documented_tiers_count"]].median())
```

```sql
-- DuckDB one-liner
SELECT category, pricing_model, COUNT(*) AS tools, MEDIAN(starting_price_usd_monthly) AS median_usd
FROM read_csv_auto('b2b_ai_pricing_benchmark_2027_sample100.csv')
GROUP BY 1, 2
ORDER BY tools DESC;
```

---

## Related Open Benchmarks & Calculators
- **B2B AI & SaaS TCO Calculators (80+ Browser Tools)**: [https://useaitools.me/tools/](https://useaitools.me/tools/)
- **Live `/llms.txt` & Enterprise GEO Readiness Auditor**: [https://useaitools.me/audit/](https://useaitools.me/audit/)
- **Weekly B2B AI GEO Leaderboard**: [https://useaitools.me/leaderboard/](https://useaitools.me/leaderboard/)
- **Vendor Listing & Google OAuth Claim Console**: [https://useaitools.me/developers/](https://useaitools.me/developers/)
