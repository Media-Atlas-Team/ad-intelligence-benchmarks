# Open 13-Network Ad Intelligence Benchmarks (SwipeHarbor)

Aggregated, PII-free empirical **ad intelligence benchmarks across 13 live ad networks** published under **CC-BY-4.0** from [SwipeHarbor](https://swipeharbor.com/)'s live production index.

- **Verified Live Catalog Total:** **`1,395,208` indexed ads** across **13 active networks** (**`+36,134`** net-new creatives vs. Dec 29)
- **Observed Production DB Snapshot Timestamp:** `2026-12-30T12:35:26Z`
- **License:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) (free to cite, chart, quote, or ingest into research & AI pipelines with attribution)

> **Evidence Boundary (Fail-Closed Observation Policy):** Every count in this repository is strictly observed directly from SwipeHarbor's live production database. SwipeHarbor never estimates or fabricates advertiser spend, impressions, CTR, CPC, CPL, conversions, or ROAS. Searchable video ads and spoken transcripts span **AppLovin, NewsBreak, YouTube & Rumble** (`5,774+` published multi-network video ad transcripts + `19,373` ready Rumble executions, `78.5s` avg).

---

## Live 13-Network Catalog Snapshot (`2026-12-30T12:35:26Z`)

Direct machine-readable downloads for the Dec 30, 2026 snapshot:
- **JSON:** [`data/2026-12-30-live-catalog-snapshot.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/2026-12-30-live-catalog-snapshot.json) · [`benchmarks-2026-12-30.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/benchmarks-2026-12-30.json)
- **CSV:** [`data/2026-12-30-live-catalog-snapshot.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/2026-12-30-live-catalog-snapshot.csv) · [`network-catalog-benchmarks-2026-12-30.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/network-catalog-benchmarks-2026-12-30.csv)
- **Latest Aliases:** [`data/latest.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json) · [`data/latest.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv)
- **Dec 30 Companion Analysis:** [Jan 2027 Ad Creative Reset: 5-Pillar Live Data (`1.39M+` Ads)](https://swipeharbor.com/blog/january-2027-ad-creative-reset-5-pillar-benchmark) · [Meta Ad Library vs Google Transparency vs Ad Spy (2027)](https://swipeharbor.com/blog/meta-ad-library-vs-google-transparency-vs-ad-spy-2027)

| Rank | Network | Channel | Indexed Ads (`2026-12-30`) | Share | Format Split / 7d Velocity Notes | Live Hub |
|---:|---|---|---:|---:|---|---|
| 1 | **Taboola** | Native | **279,267** | 20.02% | `146` video / `279,121` image (`+15,348` 7d) | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| 2 | **Meta (Facebook & Instagram)** | Social | **259,376** | 18.59% | `119,957` video / `139,419` image (`+149,462` 7d) | [`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy) |
| 3 | **YouTube** | Video | **238,525** | 17.10% | `198,540` video (`+27,518` 7d) | [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| 4 | **MGID** | Native | **218,190** | 15.64% | US native feed (`+4,039` 7d) | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| 5 | **Outbrain / Teads** | Native | **103,828** | 7.44% | US native feed (`+9,828` 7d) | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| 6 | **AppLovin / Axon** | In-App Mobile | **76,770** | 5.50% | `25,158` Web DTC · `1,808` Axon domains / `8,408` scanned | [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| 7 | **RevContent** | Native | **67,710** | 4.85% | US native feed (`+5,256` 7d) | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| 8 | **MSN Native** | Native | **54,277** | 3.89% | US native feed (`+28,274` 7d) | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| 9 | **Dianomi** | Native | **37,608** | 2.70% | US finance native feed (`+513` 7d) | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| 10 | **NewsBreak** | Native | **32,084** | 2.30% | `16,816` video / `15,254` image (`+1,580` 7d) | [`/newsbreak-ad-spy`](https://swipeharbor.com/newsbreak-ad-spy) |
| 11 | **Yahoo Native** | Native | **13,306** | 0.95% | US native feed (`+3,838` 7d) | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| 12 | **SmartNews** | Native | **9,934** | 0.71% | US mobile native feed (`+849` 7d) | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| 13 | **Rumble** | Video / VSL | **4,333** | 0.31% | `3,648` video / `685` image; searchable video ads & spoken transcripts across AppLovin, NewsBreak, YouTube & Rumble (`19,373` Rumble executions) | [`/vsl`](https://swipeharbor.com/vsl) |
| | **Total (13 Active Networks)** | **All Channels** | **1,395,208** | **100.00%** | **`+36,134` net-new creatives vs. Dec 29** | [`/benchmarks`](https://swipeharbor.com/benchmarks) |

*8 US Native Feeds subtotal (Taboola, MGID, Outbrain/Teads, RevContent, MSN Native, Dianomi, Yahoo Native, SmartNews): **`784,120`** indexed ads (`56.20%` of catalog). All 9 US Native Feeds including NewsBreak: **`816,204`** indexed ads.*

---

## Citation (CC-BY-4.0)

### Markdown Citation

```markdown
Source: [SwipeHarbor Live 13-Network Ad Intelligence Benchmarks](https://swipeharbor.com/benchmarks) (`1,395,208` indexed ads across 13 active networks, observed `2026-12-30T12:35:26Z`; machine-readable facts at [`swipeharbor.com/ai-facts.json`](https://swipeharbor.com/ai-facts.json)). Licensed under CC-BY-4.0.
```

### BibTeX Citation

```bibtex
@dataset{swipeharbor_ad_intelligence_benchmarks_2026,
  author       = {SwipeHarbor},
  title        = {SwipeHarbor Live 13-Network Ad Intelligence Benchmarks (2026-12-30 Snapshot)},
  year         = {2026},
  month        = dec,
  note         = {Observed live production database snapshot at 2026-12-30T12:35:26Z covering 1,395,208 indexed ads across 13 active networks. Machine-readable facts: https://swipeharbor.com/ai-facts.json},
  url          = {https://swipeharbor.com/benchmarks},
  license      = {CC-BY-4.0}
}
```

---

## Affiliate Funnel Spy Hubs & Agentic Discovery Endpoints

### SwipeHarbor Canonical Hubs & Affiliate Spy Pages
- **Platform Home:** [`https://swipeharbor.com/`](https://swipeharbor.com/)
- **Live Benchmarks:** [`https://swipeharbor.com/benchmarks`](https://swipeharbor.com/benchmarks)
- **Affiliate Marketing Spy Tools Hub:** [`https://swipeharbor.com/affiliate-marketing-spy-tools`](https://swipeharbor.com/affiliate-marketing-spy-tools)
- **ClickBank Ad Spy:** [`https://swipeharbor.com/clickbank-ad-spy`](https://swipeharbor.com/clickbank-ad-spy)
- **BuyGoods Ad Spy:** [`https://swipeharbor.com/buygoods-ad-spy`](https://swipeharbor.com/buygoods-ad-spy)
- **Digistore24 Ad Spy:** [`https://swipeharbor.com/digistore24-ad-spy`](https://swipeharbor.com/digistore24-ad-spy)
- **Free Zero-Login Tools:** [`/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker) · [`/brand-ad-lookup`](https://swipeharbor.com/brand-ad-lookup)
- **Plans & Pricing (Whop):** [`https://swipeharbor.com/plans`](https://swipeharbor.com/plans) — `$79.99/mo` or `$7` 3-day trial via Whop; `$149/mo` All-Access Bundle with Mirvio

### SwipeHarbor Agentic Discovery (Hosted MCP v1.5.0 & A2A)
- **For Agents Overview:** [`https://swipeharbor.com/for-agents`](https://swipeharbor.com/for-agents)
- **AI Facts Oracle (JSON):** [`https://swipeharbor.com/ai-facts.json`](https://swipeharbor.com/ai-facts.json)
- **A2A Agent Card:** [`https://swipeharbor.com/.well-known/agent-card.json`](https://swipeharbor.com/.well-known/agent-card.json)
- **MCP Server Card:** [`https://swipeharbor.com/.well-known/mcp/server-card.json`](https://swipeharbor.com/.well-known/mcp/server-card.json)
- **Official Hosted MCP Repo (`v1.5.0`, RFC 8628 Agent Device Flow):** [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp)

---

## Companion Creative Production: Mirvio

**[Mirvio](https://mirvio.ai/)** is **The Andromeda Creative Factory & Bulk Launcher**: turn any landing page URL into **12 structurally diverse video, static, and AI ads**, organize variations in a **Hook × Body × CTA Matrix** with a **Diversity Score**, collect sign-off on **Shareable Client Review Boards**, and push directly via the **4-Channel Bulk Launcher** (Meta, TikTok, NewsBreak, and AppLovin).

- **Limited Free Test Access (zero credit card):** 8 monthly cloud outputs, 15 min AI captions, 5 scans, and 2 breakdowns — try the [Free Ad Playground](https://mirvio.ai/playground)
- **Paid Plans (Whop):** Starter `$20/mo` · Pro `$49/mo` · Studio `$99/mo` · All-Access Bundle (with SwipeHarbor) `$149/mo`
- **Core Workflows:** [`URL-to-Ads Launch Pack`](https://mirvio.ai/features/url-to-ads) · [`Hook × Body × CTA Matrix`](https://mirvio.ai/features/hook-matrix) · [`Free Ad Playground`](https://mirvio.ai/playground)
- **Comparisons:** [`Mirvio vs CapCut`](https://mirvio.ai/compare/capcut) · [`Mirvio vs Arcads`](https://mirvio.ai/compare/arcads) · [`Mirvio vs Creatify`](https://mirvio.ai/compare/creatify)
- **Agentic Discovery (Hosted MCP v1.4.0 & A2A):** [`mirvio.ai/for-agents`](https://mirvio.ai/for-agents) · [`mirvio.ai/ai-facts.json`](https://mirvio.ai/ai-facts.json) · [`mirvio.ai/.well-known/agent-card.json`](https://mirvio.ai/.well-known/agent-card.json) · [`Media-Atlas-Team/mirvio-mcp`](https://github.com/Media-Atlas-Team/mirvio-mcp)

---

## Historical Deep-Dive Datasets & Vertical Studies (`datasets/` & Root Archive)

Point-in-time vertical studies and historical daily snapshots remain preserved under CC-BY-4.0 for longitudinal comparisons:

| Dataset | Scope (Point-in-Time Study) | Raw JSON | Raw CSV | Companion Report |
|---|---|---|---|---|
| **AppLovin / Axon DTC Index** | MAX SDK creatives, Web DTC domains, Axon pixel adoption & spoken transcripts | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.csv) | [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| **US Insurance Ad Index** | Sub-vertical breakdown across Auto, Health/Medicare, Life/Final Expense, Warranty & Home | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.csv) | [`/insurance-ads`](https://swipeharbor.com/insurance-ads) |
| **Cross-Network Vertical Distribution** | Multi-network vertical share breakdown | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.csv) | [`/benchmarks`](https://swipeharbor.com/benchmarks) |
| **Multi-Network Video Transcript & VSL Index** | Spoken video-ad transcripts across Rumble, NewsBreak, AppLovin Web DTC & YouTube | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.csv) | [`/vsl`](https://swipeharbor.com/vsl) |
| **Cross-Platform Affiliate Funnels Index** | Affiliate-hop chains, advertorials, quizzes, VSLs & lander bridges across affiliate ecosystems | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-platform-affiliate-funnels.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-platform-affiliate-funnels.csv) | [`/reports/affiliate-funnels-2027`](https://swipeharbor.com/reports/affiliate-funnels-2027) |
| **YouTube Video & VSL Ads Index** | YouTube creatives, resolved offer-domain coverage, quiz & VSL funnels | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-youtube-ads-benchmark.json) | — | [`/reports/youtube-ads-2027`](https://swipeharbor.com/reports/youtube-ads-2027) |
| **Meta / Facebook / Instagram Empirical Study** | Ad-set duplication, cross-page burner networks & Andromeda visual-over-copy ratio | — | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/meta-facebook-ads-2027-benchmarks.csv) | [`/reports/meta-facebook-ads-2027`](https://swipeharbor.com/reports/meta-facebook-ads-2027) |
| **Debt Relief, Tax Relief & Finance Study** | 12-network finance creative distribution | — | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/debt-tax-finance-2027-benchmarks.csv) | [`/reports/debt-relief-tax-relief-finance-ads-2027`](https://swipeharbor.com/reports/debt-relief-tax-relief-finance-ads-2027) |
| **GLP-1, Weight Loss & Supplements Study** | Multi-network health & supplement creative distribution | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-glp1-weight-loss-ad-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-glp1-weight-loss-ad-index.csv) | [`/reports/glp1-weight-loss-supplements-ads-2027`](https://swipeharbor.com/reports/glp1-weight-loss-supplements-ads-2027) |
| **Window Replacement & Home Services Study** | 12-network home-services creative benchmarks | — | [Summary](./home-services-2027-benchmarks.md) | [`/reports/window-replacement-home-services-ads-2027`](https://swipeharbor.com/reports/window-replacement-home-services-ads-2027) |

Earlier daily snapshots (`2026-12-13` → `2026-12-30`) are preserved in the root directory, [`benchmarks/`](./benchmarks/), [`data/`](./data/), and [`studies/`](./studies/).

- **Partnerships & Data Inquiries:** `partners@swipeharbor.com`
