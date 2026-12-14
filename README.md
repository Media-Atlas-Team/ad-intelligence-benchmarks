# Direct-Response Ad Intelligence Benchmarks (Media Atlas)

Aggregated, PII-free empirical benchmarks across **11 live native & video advertising networks** measured from SwipeHarbor's production index (**742,767** total indexed creatives; **180,632** new in trailing 7d; **1,837** enabled native placements across **13** lanes as of `2026-12-14T19:55:02Z`).

> **Canonical Sources & Free Tools (Media Atlas):**
> [Live Benchmarks](https://swipeharbor.com/benchmarks) · [Trending Creatives](https://swipeharbor.com/trending) · [Free Funnel Audit](https://swipeharbor.com/tools/funnel-audit) · [MSN Native Ad Spy](https://swipeharbor.com/msn-native-ad-spy) · [Yahoo Native Ad Spy](https://swipeharbor.com/yahoo-native-ad-spy) · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup)  
> [Final Expense Ads](https://swipeharbor.com/ads/final-expense) · [Medicare Ads](https://swipeharbor.com/ads/medicare) · [Mass Tort Ads](https://swipeharbor.com/ads/mass-torts) · [BizOpp Ads](https://swipeharbor.com/ads/bizopp)  
> [Mirvio Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) · [Paid Video Specs Guide](https://mirvio.ai/specs) · [Mirvio 56+ Free Tools](https://mirvio.ai/tools)  
> **MCP Registry:** `com.swipeharbor/swipeharbor@1.4.0` (`Media-Atlas-Team/swipeharbor-mcp`, 13 tools / 11 networks) · `ai.mirvio/cloud-video-tools@1.1.1` (`Media-Atlas-Team/mirvio-mcp`)

---

## 1. Multi-Network Ad Catalog & 7-Day Velocity (Snapshot `2026-12-14T19:55:02Z`)

| Network | Channel | Total Indexed Ads | New Ads (7d) | Video Creatives | Image Creatives | Video Share |
|---|---|---:|---:|---:|---:|---:|
| `taboola` | native | 231,861 | 48,692 | 131 | 231,730 | 0.1% |
| `mgid` | native | 187,957 | 50,411 | 0 | 187,957 | 0.0% |
| `youtube` | video | 113,077 | 31,021 | 74,024 | 0 | 65.5% |
| `outbrain` | native | 77,256 | 29,770 | 0 | 77,256 | 0.0% |
| `revcontent` | native | 53,792 | 13,471 | 0 | 53,792 | 0.0% |
| `dianomi` | native | 35,815 | 4,610 | 0 | 35,815 | 0.0% |
| `newsbreak` | native | 27,937 | 2,079 | 13,787 | 14,136 | 49.4% |
| `smartnews` | native | 8,248 | 506 | 0 | 8,248 | 0.0% |
| `rumble` | video | 4,181 | 72 | 3,537 | 644 | 84.6% |
| `msn_native` | native | 2,060 | *newly added* | 0 | 2,060 | 0.0% |
| `yahoo_native` | native | 583 | *newly added* | 0 | 583 | 0.0% |
| **Total (`11` networks)** | **all** | **742,767** | **180,632** | **91,479** | **612,221** | **12.3%** |

*(MSN Native and Yahoo Native entered the live production index in Dec 2026; YouTube's catalog indexes playable video ads and ad transparency metadata where `39,053` records have pending format classification. See `benchmarks-2026-12-14.json` and `network-catalog-benchmarks-2026-12-14.csv`.)*

---

## 2. Active Native Placement Registry (`1,837` Enabled Placements Across `13` Lanes)

| Lane | Enabled Placements |
|---|---:|
| `mgid` | 351 |
| `taboola` | 322 |
| `outbrain` | 293 |
| `revcontent` | 279 |
| `dianomi` | 123 |
| `yahoo_native` | 117 |
| `msn_native` | 115 |
| `newsbreak` | 84 |
| `smartnews` | 73 |
| `nativo` | 20 |
| `teads` | 20 |
| `triplelift` | 20 |
| `newsletter_ads` | 20 |
| **Total (`13` lanes)** | **1,837** |

---

## 3. Classifier v3: Direct-Response / Pay-Per-Call vs. Search Arbitrage (`2026-12-14`)

Across regulated direct-response verticals, separating true direct-response / pay-per-call funnels from parked search-arbitrage feed landers materially changes swipe quality:

| Vertical | Direct-Response / Pay-Per-Call | Search Arbitrage | Total Classified | DR / PPC Share |
|---|---:|---:|---:|---:|
| `final_expense` | 214 | 27 | 241 | 88.8% |
| `medicare` | 1,051 | 1,199 | 2,250 | 46.7% |
| `mass_tort` | 887 | 439 | 1,326 | 66.9% |
| **Combined (3 regulated verticals)** | **2,152** | **1,665** | **3,817** | **56.4%** |

---

## 4. Spoken Video Ad Transcript Corpus (`Rumble Video Ads`) & BizOpp Corpus

- **Indexed Spoken Rumble Video Ad Transcripts:** `13,281` (mean duration `82.7s`)
- **BizOpp & Make Money Online Corpus:** `2,644` verified creatives (`2,105` NewsBreak creatives across `1,014` distinct advertisers + `539` spoken Rumble video ad transcripts)

---

## 5. NewsBreak 7-Day Category Velocity (`2026-12-14`)

| Rank | Primary Category | Active Ads (7d) | Distinct Advertisers | Avg Resightings |
|---:|---|---:|---:|---:|
| 1 | `unknown` | 1,216 | 528 | 67.51 |
| 2 | `health` | 735 | 241 | 137.09 |
| 3 | `other` | 318 | 119 | 151.18 |
| 4 | `ecommerce` | 189 | 123 | 54.82 |
| 5 | `apps` | 145 | 81 | 454.44 |
| 6 | `wealth` | 118 | 56 | 98.93 |
| 7 | `relationships` | 76 | 54 | 32.74 |
| 8 | `insurance` | 42 | 22 | 46.81 |
| 9 | `make_money_online` | 26 | 11 | 87.54 |
| 10 | `survival` | 19 | 9 | 19.47 |
| 11 | `lead_generation` | 16 | 2 | 29.44 |
| 12 | `benefits` | 5 | 5 | 2,642.60 |

---

## Methodology & Privacy Scope

- **Zero PII / Zero Proprietary Source:** Strictly aggregated network, format, placement, duration, and category counters. Customer records and internal capture infrastructure remain private.
- **License (`CC-BY-4.0`):** Free to quote, cite, or graph with attribution:
  > Source: SwipeHarbor Live Ad Intelligence Index by Media Atlas (`https://swipeharbor.com/benchmarks`, verified 2026-12-14).
- **Contact:** `contact@mediaatl.as`
