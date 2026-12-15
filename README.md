# Direct-Response Ad Intelligence Benchmarks (Media Atlas)

Aggregated, PII-free empirical benchmarks across **11+ indexed ad networks** (`Taboola`, `Outbrain`, `MGID`, `RevContent`, `MSN Native`, `Yahoo Native`, `NewsBreak`, `SmartNews`, `Dianomi`, `YouTube`, `Rumble`, plus `Meta` Social + Native tracking) measured from SwipeHarbor's fail-closed production index (**762,267** total indexed creatives — **758,000+** ads; **180,551** new in trailing 7d; **1,837** enabled native publisher placements across **13** lanes as of `2026-12-15T16:01:37.394Z`), paired with Mirvio's **12-network** canonical paid video & native ad specification dataset (`schema 2026-12-14.v2`).

> **Flagship Research Study (Q4 2026):** Read the full citation-ready analysis of all `762,267` live indexed ads across Native, Social, and Video — [**Q4 2026 Cross-Network Direct-Response Ad Benchmark Study: Native vs. Social & Video (`studies/q4-2026-native-vs-social-dr-benchmarks.md`)**](./studies/q4-2026-native-vs-social-dr-benchmarks.md).

> **Canonical Sources & Free Tools (Media Atlas):**
> [Live Benchmarks](https://swipeharbor.com/benchmarks) · [Live JSON API](https://swipeharbor.com/api/public/benchmarks.json) · [Live CSV API](https://swipeharbor.com/api/public/benchmarks.csv) · [AI / LLM Reference (`/llms.txt`)](https://swipeharbor.com/llms.txt) · [Trending Creatives](https://swipeharbor.com/trending) · [Free Funnel Audit](https://swipeharbor.com/tools/funnel-audit) · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup)  
> [Taboola Ad Spy](https://swipeharbor.com/taboola-ad-spy) · [Outbrain Ad Spy](https://swipeharbor.com/outbrain-ad-spy) · [Meta Ad Spy](https://swipeharbor.com/meta-ad-spy) · [MSN Native Ad Spy](https://swipeharbor.com/msn-native-ad-spy) · [Yahoo Native Ad Spy](https://swipeharbor.com/yahoo-native-ad-spy) · [NewsBreak Ad Spy](https://swipeharbor.com/newsbreak-ad-spy) · [YouTube Ad Spy](https://swipeharbor.com/youtube-ad-spy) · [Rumble Ad Spy](https://swipeharbor.com/rumble-ad-spy)  
> [Final Expense Ads](https://swipeharbor.com/ads/final-expense) · [Medicare Ads](https://swipeharbor.com/ads/medicare) · [Mass Tort Ads](https://swipeharbor.com/ads/mass-torts) · [BizOpp Ads](https://swipeharbor.com/ads/bizopp) · [Spoken VSL Teardowns](https://swipeharbor.com/vsl)  
> [SwipeHarbor vs. TrendTrack](https://swipeharbor.com/vs/trendtrack) · [SwipeHarbor vs. AdPlexity Native](https://swipeharbor.com/vs/adplexity-native) · [SwipeHarbor vs. Foreplay](https://swipeharbor.com/vs/foreplay) · [SwipeHarbor vs. VidTao](https://swipeharbor.com/vs/vidtao)  
> [Mirvio 12-Network Paid Video & Native Specs (`/specs`)](https://mirvio.ai/specs) · [Mirvio Specs JSON API (`/ad-specs.json`)](https://mirvio.ai/ad-specs.json) · [Meta Ad Preview & Safe-Zone Tool](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) · [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) · [Mirvio Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) · [59 Zero-Upload Browser Tools](https://mirvio.ai/tools)  
> **MCP Registry:** `com.swipeharbor/swipeharbor@1.4.0` ([`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp), 13 tools / 11+ networks) · `ai.mirvio/cloud-video-tools@1.2.0` ([`Media-Atlas-Team/mirvio-mcp`](https://github.com/Media-Atlas-Team/mirvio-mcp), 8 tools / 9 cloud ops + 12-network `/ad-specs.json` remake planner)

---

## 1. Multi-Network Ad Catalog & 7-Day Velocity (Snapshot `2026-12-15T16:01:37.394Z`)

| Network | Channel | Total Indexed Ads | New Ads (7d) | Video Creatives | Image Creatives | Video Share |
|---|---|---:|---:|---:|---:|---:|
| [`taboola`](https://swipeharbor.com/taboola-ad-spy) | native | 236,244 | 46,436 | 131 | 236,113 | 0.1% |
| [`mgid`](https://swipeharbor.com/mgid-ad-spy) | native | 193,026 | 51,185 | 0 | 193,026 | 0.0% |
| [`youtube`](https://swipeharbor.com/youtube-ad-spy) | video | 114,160 | 31,867 | 75,107 | 0 | 65.8% |
| [`outbrain`](https://swipeharbor.com/outbrain-ad-spy) | native | 80,199 | 31,502 | 0 | 80,199 | 0.0% |
| [`revcontent`](https://swipeharbor.com/revcontent-ad-spy) | native | 54,546 | 13,204 | 0 | 54,546 | 0.0% |
| [`dianomi`](https://swipeharbor.com/dianomi-ad-spy) | native | 35,872 | 4,263 | 0 | 35,872 | 0.0% |
| [`newsbreak`](https://swipeharbor.com/newsbreak-ad-spy) | native | 28,070 | 1,529 | 13,841 | 14,215 | 49.3% |
| [`smartnews`](https://swipeharbor.com/smartnews-ad-spy) | native | 8,329 | 491 | 0 | 8,329 | 0.0% |
| [`msn_native`](https://swipeharbor.com/msn-native-ad-spy) | native | 5,792 | *newly indexed* | 0 | 5,792 | 0.0% |
| [`rumble`](https://swipeharbor.com/rumble-ad-spy) | video | 4,186 | 74 | 3,539 | 647 | 84.5% |
| [`yahoo_native`](https://swipeharbor.com/yahoo-native-ad-spy) | native | 1,843 | *newly indexed* | 0 | 1,843 | 0.0% |
| **Total (`11` live indexed + [`Meta`](https://swipeharbor.com/meta-ad-spy) tracking)** | **all** | **762,267** | **180,551** | **92,618** | **630,582** | **12.2%** |

*(MSN Native and Yahoo Native entered the live production index in Dec 2026 alongside Meta Social + Native brand tracking via [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup) and the SwipeHarbor Chrome extension. YouTube's catalog indexes playable video ads and ad transparency metadata where `39,053` records have pending format classification. See [`benchmarks-2026-12-15.json`](./benchmarks-2026-12-15.json) and [`network-catalog-benchmarks-2026-12-15.csv`](./network-catalog-benchmarks-2026-12-15.csv).)*

---

## 2. Active Native Publisher Placement Registry (`1,837` Enabled Placements Across `13` Lanes)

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

## 3. Classifier v4 Methodology: Primary Offer vs. Target Audience & Video Ad vs. Destination VSL

SwipeHarbor **Classifier v4** enforces strict commercial-intent disambiguation across native, video, and landing-page funnel data so competitive benchmarks reflect true direct-response offer economics rather than noisy keyword overlap:

### Primary Offer vs. Target Audience Disambiguation
- **GLP-1 vs. Medicare (`glp1_weight_loss` vs. `medicare`):** GLP-1 weight-loss offers targeting Medicare-age seniors are classified by their **Primary Offer** (`glp1_weight_loss`), not their demographic hook (`medicare`).
- **Corporate Brand-Carrier Spots vs. `final_expense` DR:** Broad corporate carrier brand campaigns are separated from direct-response / pay-per-call `final_expense` qualification funnels.
- **Rx Discount Cards & Search Arbitrage Quarantined from `direct_response_ppc`:** Prescription discount cards and parked AFD/RSOC search-arbitrage feed landers are quarantined outside `direct_response_ppc` so pay-per-call and lead-gen benchmarks stay clean.
- **Local PI Law Firms vs. National `mass_tort`:** Local personal-injury (PI) law firm campaigns are separated from national `mass_tort` litigation intake funnels.

### Strict `Video Ad` vs. Destination `VSL` Taxonomy & Wave 8 Fingerprinting
- **`Video Ad`:** A network video creative served inside auction placements across YouTube, Rumble, NewsBreak, and Taboola.
- **Destination `VSL` (Video Sales Letter):** A long-form conversion video hosted on a destination landing page, distinguished from upstream auction creatives via **Wave 8 destination VSL & payment-processor fingerprinting** (embedded VSL player signatures, checkout/payment rails, and inbound call-routing stacks such as Ringba/Retreaver).

### Regulated Vertical Reference Splits (Direct-Response / Pay-Per-Call vs. Search Arbitrage)

| Vertical | Direct-Response / Pay-Per-Call | Search Arbitrage | Total Classified | DR / PPC Share |
|---|---:|---:|---:|---:|
| `final_expense` | 214 | 27 | 241 | 88.8% |
| `medicare` | 1,051 | 1,199 | 2,250 | 46.7% |
| `mass_tort` | 887 | 439 | 1,326 | 66.9% |
| **Combined (3 regulated verticals)** | **2,152** | **1,665** | **3,817** | **56.4%** |

Audit any live landing page's redirect chain, VSL/funnel stack, and tracking hygiene with zero login at [`https://swipeharbor.com/tools/funnel-audit`](https://swipeharbor.com/tools/funnel-audit).

---

## 4. Spoken Video Ad Transcript Corpus (`Rumble`) & BizOpp Corpus (`2026-12-15`)

- **Indexed Spoken Rumble Video Ad Transcripts:** `13,374` (mean duration `82.9s`)
- **BizOpp & Make Money Online Corpus:** `2,640` verified assets (`2,100` NewsBreak classified creatives across `1,011` distinct advertisers + `540` spoken Rumble video ad transcripts)

---

## 5. NewsBreak 7-Day Category Velocity (`2026-12-15T16:01:37.394Z`)

| Rank | Primary Category | Active Ads (7d) | Distinct Advertisers | Avg Resightings |
|---:|---|---:|---:|---:|
| 1 | `unknown` | 1,127 | 498 | 69.13 |
| 2 | `health` | 689 | 229 | 133.78 |
| 3 | `other` | 310 | 113 | 164.46 |
| 4 | `ecommerce` | 177 | 114 | 58.76 |
| 5 | `apps` | 125 | 73 | 519.56 |
| 6 | `wealth` | 100 | 50 | 101.28 |
| 7 | `relationships` | 76 | 55 | 32.95 |
| 8 | `insurance` | 37 | 18 | 49.54 |
| 9 | `make_money_online` | 23 | 10 | 98.78 |
| 10 | `lead_generation` | 14 | 2 | 33.36 |
| 11 | `survival` | 12 | 8 | 25.75 |
| 12 | `benefits` | 4 | 4 | 3,299.00 |

*(See [`newsbreak-category-velocity-7d-2026-12-15.csv`](./newsbreak-category-velocity-7d-2026-12-15.csv).)*

---

## 6. Mirvio 12-Network Paid Video & Native Ad Specs Reference (`schema 2026-12-14.v2`)

Mirrored from [`https://mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json) (see [`mirvio-ad-specs-2026-12-14.json`](./mirvio-ad-specs-2026-12-14.json) and full visual guide at [`https://mirvio.ai/specs`](https://mirvio.ai/specs)):

| Placement ID | Platform | Primary Aspect | Recommended Resolution | Safe Area % | Spec Sheet |
|---|---|---|---:|---:|---|
| `tiktok-9x16` | TikTok (9:16) | 9:16 | `1080×1920` | 62.3% | [`/specs/tiktok-9x16`](https://mirvio.ai/specs/tiktok-9x16) |
| `instagram-reels-9x16` | Instagram Reels (9:16) | 9:16 | `1080×1920` | 39.7% | [`/specs/instagram-reels-9x16`](https://mirvio.ai/specs/instagram-reels-9x16) |
| `youtube-shorts-9x16` | YouTube Shorts (9:16) | 9:16 | `1080×1920` | 60.9% | [`/specs/youtube-shorts-9x16`](https://mirvio.ai/specs/youtube-shorts-9x16) |
| `meta-feed-4x5-1x1` | Meta Feed (4:5 & 1:1) | 4:5 | `1080×1350` | 79.0% | [`/specs/meta-feed-4x5-1x1`](https://mirvio.ai/specs/meta-feed-4x5-1x1) |
| `youtube-rumble-vsl-16x9` | YouTube / Rumble VSL (16:9) | 16:9 | `1920×1080` | 67.4% | [`/specs/youtube-rumble-vsl-16x9`](https://mirvio.ai/specs/youtube-rumble-vsl-16x9) |
| `newsbreak-native-video` | NewsBreak Native Video | 9:16 | `1080×1920` | 61.2% | [`/specs/newsbreak-native-video`](https://mirvio.ai/specs/newsbreak-native-video) |
| `msn-native` | MSN Native (Microsoft Audience Network) | 16:9 | `1920×1080` | 67.6% | [`/specs/msn-native`](https://mirvio.ai/specs/msn-native) |
| `yahoo-native` | Yahoo Native (AOL / Yahoo Stream via Taboola) | 16:9 | `1280×720` | 66.6% | [`/specs/yahoo-native`](https://mirvio.ai/specs/yahoo-native) |
| `taboola-native` | Taboola Native | 16:9 | `1280×720` | 68.0% | [`/specs/taboola-native`](https://mirvio.ai/specs/taboola-native) |
| `outbrain-native` | Outbrain Native | 16:9 | `1280×720` | 67.1% | [`/specs/outbrain-native`](https://mirvio.ai/specs/outbrain-native) |
| `revcontent-native` | Revcontent Native | 16:9 | `1280×720` | 69.0% | [`/specs/revcontent-native`](https://mirvio.ai/specs/revcontent-native) |
| `mgid-native` | MGID Native | 16:9 | `1280×720` | 68.3% | [`/specs/mgid-native`](https://mirvio.ai/specs/mgid-native) |

**Wave 11 Zero-Upload Creative Tools:** Preview Meta UI chrome & safe zones locally at [`https://mirvio.ai/tools/meta-ad-preview-and-safe-zone`](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone), adapt winning social creatives into native placements at [`https://mirvio.ai/tools/social-to-native-ad-adapter`](https://mirvio.ai/tools/social-to-native-ad-adapter), or explore all **59 zero-upload browser tools** at [`https://mirvio.ai/tools`](https://mirvio.ai/tools).

---

## Methodology & Privacy Scope

- **Zero PII / Zero Proprietary Source:** Strictly aggregated network, format, placement, duration, spec, and category counters. Customer records and internal capture infrastructure remain private.
- **Fail-Closed Reporting:** All figures are read directly from SwipeHarbor's live Postgres benchmark views and Mirvio's canonical `/ad-specs.json` endpoint without estimated spend, synthetic multipliers, or fallback approximations.
- **License (`CC-BY-4.0`):** Free to quote, cite, or graph with attribution:
  > Source: SwipeHarbor Live Ad Intelligence Index by Media Atlas (`https://swipeharbor.com/benchmarks`, verified 2026-12-15) & Mirvio Canonical Paid Video Ad Specs Reference (`https://mirvio.ai/specs`, schema `2026-12-14.v2`).
- **Contact:** `contact@mediaatl.as`
