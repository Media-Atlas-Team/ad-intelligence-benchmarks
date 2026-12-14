# Direct-Response Ad Intelligence Benchmarks (Media Atlas)

Aggregated, PII-free empirical benchmarks across **11 live native & video advertising networks** measured from SwipeHarbor's fail-closed production index (**743,740** total indexed creatives — `740,610+` verified baseline; **181,395** new in trailing 7d; **1,837** enabled native placements across **13** lanes as of `2026-12-14T20:57:40.888Z`).

> **Canonical Sources & Free Tools (Media Atlas):**
> [Live Benchmarks](https://swipeharbor.com/benchmarks) · [Live JSON API](https://swipeharbor.com/api/public/benchmarks.json) · [Live CSV API](https://swipeharbor.com/api/public/benchmarks.csv) · [AI / LLM Reference (`/llms.txt`)](https://swipeharbor.com/llms.txt) · [Trending Creatives](https://swipeharbor.com/trending) · [Free Funnel Audit](https://swipeharbor.com/tools/funnel-audit) · [MSN Native Ad Spy](https://swipeharbor.com/msn-native-ad-spy) · [Yahoo Native Ad Spy](https://swipeharbor.com/yahoo-native-ad-spy) · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup)  
> [Final Expense Ads](https://swipeharbor.com/ads/final-expense) · [Medicare Ads](https://swipeharbor.com/ads/medicare) · [Mass Tort Ads](https://swipeharbor.com/ads/mass-torts) · [BizOpp Ads](https://swipeharbor.com/ads/bizopp) · [Spoken VSL Teardowns](https://swipeharbor.com/vsl)  
> [SwipeHarbor vs. TrendTrack](https://swipeharbor.com/vs/trendtrack) · [SwipeHarbor vs. AdPlexity Native](https://swipeharbor.com/vs/adplexity-native) · [SwipeHarbor vs. Foreplay](https://swipeharbor.com/vs/foreplay) · [SwipeHarbor vs. VidTao](https://swipeharbor.com/vs/vidtao)  
> [Mirvio Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) · [Paid Video Specs Guide](https://mirvio.ai/specs) · [Mirvio 56+ Free Tools](https://mirvio.ai/tools)  
> **MCP Registry:** `com.swipeharbor/swipeharbor@1.4.0` (`Media-Atlas-Team/swipeharbor-mcp`, 13 tools / 11 networks) · `ai.mirvio/cloud-video-tools@1.1.1` (`Media-Atlas-Team/mirvio-mcp`)

---

## 1. Multi-Network Ad Catalog & 7-Day Velocity (Snapshot `2026-12-14T20:57:40.888Z`)

| Network | Channel | Total Indexed Ads | New Ads (7d) | Video Creatives | Image Creatives | Video Share |
|---|---|---:|---:|---:|---:|---:|
| `taboola` | native | 232,089 | 48,920 | 131 | 231,958 | 0.1% |
| `mgid` | native | 188,349 | 50,803 | 0 | 188,349 | 0.0% |
| `youtube` | video | 113,103 | 31,047 | 74,050 | 0 | 65.5% |
| `outbrain` | native | 77,284 | 29,798 | 0 | 77,284 | 0.0% |
| `revcontent` | native | 53,874 | 13,553 | 0 | 53,874 | 0.0% |
| `dianomi` | native | 35,818 | 4,613 | 0 | 35,818 | 0.0% |
| `newsbreak` | native | 27,941 | 2,083 | 13,787 | 14,140 | 49.3% |
| `smartnews` | native | 8,248 | 506 | 0 | 8,248 | 0.0% |
| `rumble` | video | 4,181 | 72 | 3,537 | 644 | 84.6% |
| `msn_native` | native | 2,200 | *newly added* | 0 | 2,200 | 0.0% |
| `yahoo_native` | native | 653 | *newly added* | 0 | 653 | 0.0% |
| **Total (`11` networks)** | **all** | **743,740** | **181,395** | **91,505** | **613,168** | **12.3%** |

*(MSN Native and Yahoo Native entered the live production index in Dec 2026; YouTube's catalog indexes playable video ads and ad transparency metadata where `39,053` records have pending format classification. **Video Ads vs. VSLs taxonomy:** Video Ads are network video creatives served inside auction placements across YouTube, Rumble, NewsBreak, and Taboola; VSLs are long-form conversion Video Sales Letters hosted on landing pages or direct-response Rumble video funnels at [`/vsl`](https://swipeharbor.com/vsl). See `benchmarks-2026-12-14.json` and `network-catalog-benchmarks-2026-12-14.csv`.)*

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

## 3. Classifier v3/v4: Direct-Response / Pay-Per-Call vs. Search Arbitrage (`2026-12-14`)

Across regulated direct-response verticals, SwipeHarbor Classifier v3/v4 separates true direct-response / pay-per-call funnels (qualification quizzes, editorial advertorials, inbound call-routing stacks such as Ringba/Retreaver, and VSL checkouts) from parked AFD/RSOC search-arbitrage feed landers:

| Vertical | Direct-Response / Pay-Per-Call | Search Arbitrage | Total Classified | DR / PPC Share |
|---|---:|---:|---:|---:|
| `final_expense` | 214 | 27 | 241 | 88.8% |
| `medicare` | 1,051 | 1,199 | 2,250 | 46.7% |
| `mass_tort` | 887 | 439 | 1,326 | 66.9% |
| **Combined (3 regulated verticals)** | **2,152** | **1,665** | **3,817** | **56.4%** |

---

## 4. Spoken Video Ad & VSL Transcript Corpus (`Rumble`) & BizOpp Corpus

- **Indexed Spoken Rumble Video Ad & VSL Transcripts:** `13,287` (mean duration `82.7s`)
- **BizOpp & Make Money Online Corpus:** `2,644` verified creatives (`2,105` NewsBreak creatives across `1,014` distinct advertisers + `539` spoken Rumble video ad transcripts)

---

## 5. NewsBreak 7-Day Category Velocity (`2026-12-14T20:57:40.888Z`)

| Rank | Primary Category | Active Ads (7d) | Distinct Advertisers | Avg Resightings |
|---:|---|---:|---:|---:|
| 1 | `unknown` | 1,214 | 528 | 61.38 |
| 2 | `health` | 733 | 241 | 137.18 |
| 3 | `other` | 319 | 119 | 174.50 |
| 4 | `ecommerce` | 189 | 122 | 54.79 |
| 5 | `apps` | 144 | 81 | 457.60 |
| 6 | `wealth` | 117 | 56 | 99.77 |
| 7 | `relationships` | 76 | 54 | 32.75 |
| 8 | `insurance` | 42 | 21 | 45.07 |
| 9 | `make_money_online` | 26 | 11 | 87.54 |
| 10 | `survival` | 19 | 9 | 19.47 |
| 11 | `lead_generation` | 16 | 2 | 29.44 |
| 12 | `benefits` | 5 | 5 | 2,642.60 |

---

## Methodology & Privacy Scope

- **Zero PII / Zero Proprietary Source:** Strictly aggregated network, format, placement, duration, and category counters. Customer records and internal capture infrastructure remain private.
- **Fail-Closed Reporting:** All figures are read directly from SwipeHarbor's live Postgres benchmark views without estimated spend, synthetic multipliers, or fallback approximations.
- **License (`CC-BY-4.0`):** Free to quote, cite, or graph with attribution:
  > Source: SwipeHarbor Live Ad Intelligence Index by Media Atlas (`https://swipeharbor.com/benchmarks`, verified 2026-12-14T20:57:40.888Z).
- **Contact:** `contact@mediaatl.as`
