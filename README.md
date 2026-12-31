# Open 13-Network Ad Intelligence Benchmarks (SwipeHarbor)

Aggregated, PII-free empirical **ad intelligence benchmarks across 13 live ad networks** published under **CC-BY-4.0** from [SwipeHarbor](https://swipeharbor.com/)'s live production index.

- **Verified Live Catalog Total:** **`1,454,013` indexed ads** across **13 active networks** (**`+58,805`** net-new creatives vs. Dec 30)
- **Observed Production DB Snapshot Timestamp:** `2026-12-31T16:27:59.156Z`
- **License:** [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) (free to cite, chart, quote, or ingest into research & AI pipelines with attribution)

> **Evidence Boundary (Fail-Closed Observation Policy):** Every count in this repository is strictly observed directly from SwipeHarbor's live production database. SwipeHarbor never estimates or fabricates advertiser spend, impressions, CTR, CPC, CPL, conversions, or ROAS. Searchable video ads and spoken transcripts span **AppLovin, NewsBreak, YouTube & Rumble** (including **`20,756`** ready Rumble VSL transcript executions averaging `80.2s`).

---

## Live 13-Network Catalog Snapshot (`2026-12-31T16:27:59.156Z`)

Direct machine-readable downloads for the Dec 31, 2026 snapshot:
- **JSON:** [`data/2026-12-31-live-catalog-snapshot.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/2026-12-31-live-catalog-snapshot.json) · [`benchmarks-2026-12-31.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/benchmarks-2026-12-31.json)
- **CSV:** [`data/2026-12-31-live-catalog-snapshot.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/2026-12-31-live-catalog-snapshot.csv) · [`network-catalog-benchmarks-2026-12-31.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/network-catalog-benchmarks-2026-12-31.csv)
- **Latest Aliases:** [`data/latest.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json) · [`data/latest.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv)
- **Dec 31 Companion Analysis:** [2027 Ad Creative Benchmarks: `1.45M+` Ads 5-Pillar Baseline](https://swipeharbor.com/blog/2027-ad-creative-benchmarks-1-45m-ads-5-pillar-baseline) · [Video Ad Transcript Search Tools Compared (2027)](https://swipeharbor.com/blog/video-ad-transcript-search-tools-compared-2027)

| Rank | Network | Channel | Indexed Ads (`2026-12-31`) | Share | Format Split / 7d Velocity Notes | Live Hub |
|---:|---|---|---:|---:|---|---|
| 1 | **Meta (Facebook & Instagram)** | Social | **303,054** | 20.84% | `143,068` video / `159,986` image (`+43,678` vs. Dec 30) | [`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy) |
| 2 | **Taboola** | Native | **279,756** | 19.24% | `148` video / `279,608` image (`+12,041` 7d) | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| 3 | **YouTube** | Video | **242,876** | 16.70% | `202,860` playable video (`+22,017` 7d) | [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| 4 | **MGID** | Native | **218,575** | 15.03% | US native feed (`+3,345` 7d) | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| 5 | **Outbrain / Teads** | Native | **104,568** | 7.19% | US native feed (`+8,277` 7d) | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| 6 | **AppLovin / Axon** | In-App Mobile | **81,961** | 5.64% | `77,276` video / `4,685` image · `28,768` Web DTC · `1,828` Axon domains / `8,465` scanned | [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| 7 | **RevContent** | Native | **68,139** | 4.69% | US native feed (`+4,904` 7d) | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| 8 | **MSN Native** | Native | **57,135** | 3.93% | US native feed (`+25,021` 7d) | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| 9 | **Dianomi** | Native | **37,648** | 2.59% | US finance native feed (`+424` 7d) | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| 10 | **NewsBreak** | Native | **32,451** | 2.23% | `17,069` video / `15,368` image (`+1,530` 7d) | [`/newsbreak-ad-spy`](https://swipeharbor.com/newsbreak-ad-spy) |
| 11 | **Yahoo Native** | Native | **13,409** | 0.92% | US native feed (`+2,794` 7d) | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| 12 | **SmartNews** | Native | **10,099** | 0.69% | US mobile native feed (`+865` 7d) | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| 13 | **Rumble** | Video / VSL | **4,342** | 0.30% | `3,655` video / `687` image (`+40` 7d); searchable video ads & spoken transcripts across AppLovin, NewsBreak, YouTube & Rumble (`20,756` ready Rumble VSL executions, `80.2s` avg) | [`/vsl`](https://swipeharbor.com/vsl) |
| | **Total (13 Active Networks)** | **All Channels** | **1,454,013** | **100.00%** | **`+58,805` net-new creatives vs. Dec 30** | [`/benchmarks`](https://swipeharbor.com/benchmarks) |

*8 US Native Feeds subtotal (Taboola, MGID, Outbrain/Teads, RevContent, MSN Native, Dianomi, Yahoo Native, SmartNews): **`789,329`** indexed ads (`54.29%` of catalog). All 9 US Native Feeds including NewsBreak: **`821,780`** indexed ads.*

---

## Citation (CC-BY-4.0)

### Markdown Citation

```markdown
Source: [SwipeHarbor Live 13-Network Ad Intelligence Benchmarks](https://swipeharbor.com/benchmarks) (`1,454,013` indexed ads across 13 active networks, observed `2026-12-31T16:27:59.156Z`; machine-readable facts at [`swipeharbor.com/ai-facts.json`](https://swipeharbor.com/ai-facts.json)). Licensed under CC-BY-4.0.
```

### BibTeX Citation

```bibtex
@dataset{swipeharbor_ad_intelligence_benchmarks_2026,
  author       = {SwipeHarbor},
  title        = {SwipeHarbor Live 13-Network Ad Intelligence Benchmarks (2026-12-31 Snapshot)},
  year         = {2026},
  month        = dec,
  note         = {Observed live production database snapshot at 2026-12-31T16:27:59.156Z covering 1,454,013 indexed ads across 13 active networks. Machine-readable facts: https://swipeharbor.com/ai-facts.json},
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

Earlier daily snapshots (`2026-12-13` → `2026-12-31`) are preserved in the root directory, [`benchmarks/`](./benchmarks/), [`data/`](./data/), and [`studies/`](./studies/).

- **Partnerships & Data Inquiries:** `partners@swipeharbor.com`
