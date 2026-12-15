# Q4 2026 Cross-Network Direct-Response Ad Benchmark Study: Native vs. Social & Video (`762,267` Live Indexed Creatives)

**Published:** December 15, 2026 (`2026-12-15T16:01:37.394Z`)  
**Publisher:** Media Atlas — [SwipeHarbor Ad Intelligence](https://swipeharbor.com/benchmarks) & [Mirvio Creative Tools](https://mirvio.ai/tools)  
**License:** `CC-BY-4.0` (free to quote, cite, or graph with attribution)  
**Canonical Data Sources:** [`benchmarks-2026-12-15.json`](../benchmarks-2026-12-15.json) · [`network-catalog-benchmarks-2026-12-15.csv`](../network-catalog-benchmarks-2026-12-15.csv) · [`newsbreak-category-velocity-7d-2026-12-15.csv`](../newsbreak-category-velocity-7d-2026-12-15.csv) · [`mirvio-ad-specs-2026-12-14.json`](../mirvio-ad-specs-2026-12-14.json) · [Live JSON API](https://swipeharbor.com/api/public/benchmarks.json)

> **Citation:** *Source: Q4 2026 Cross-Network Direct-Response Ad Benchmark Study, SwipeHarbor Live Ad Intelligence Index by Media Atlas (https://swipeharbor.com/benchmarks, verified 2026-12-15).*

---

## Executive Summary

Across **`762,267` observed direct-response creatives** indexed live by SwipeHarbor as of **December 15, 2026** (with **`180,551` new creatives captured in the trailing 7 days** across **`1,837` enabled native publisher placements** and **`13` capture lanes**), direct-response advertising splits sharply across two structural ecosystems:

1. **Native recommendation & news feeds remain overwhelmingly static-image driven (`97.8%` static across `643,921` indexed native ads), with one major outlier — [NewsBreak](https://swipeharbor.com/newsbreak-ad-spy) — operating at near-50/50 video-to-static parity (`49.3%` video / `50.6%` static).**
   - Classic widget networks ([Taboola](https://swipeharbor.com/taboola-ad-spy), [MGID](https://swipeharbor.com/mgid-ad-spy), [Outbrain](https://swipeharbor.com/outbrain-ad-spy), [RevContent](https://swipeharbor.com/revcontent-ad-spy), [Dianomi](https://swipeharbor.com/dianomi-ad-spy), [SmartNews](https://swipeharbor.com/smartnews-ad-spy), [MSN Native](https://swipeharbor.com/msn-native-ad-spy), and [Yahoo Native](https://swipeharbor.com/yahoo-native-ad-spy)) account for **`615,851` indexed creatives** and are **`99.98%` static image** (`131` Taboola video creatives; `0` observed video across the other seven widget feeds).
2. **Video & social channels drive long-form spoken persuasion and rapid vertical creative iteration.**
   - [YouTube](https://swipeharbor.com/youtube-ad-spy) (`114,160` indexed ads, `31,867` new in trailing 7d) and [Rumble](https://swipeharbor.com/rumble-ad-spy) (`4,186` indexed ads, `84.5%` video) total **`118,346` indexed video-channel creatives**, backed by **`13,374` timed spoken Rumble video ad transcripts** averaging **`82.9` seconds** (`82,862 ms`).
   - [Meta (Facebook & Instagram Ads Library)](https://swipeharbor.com/meta-ad-spy) is tracked as a supplemental Social + Native brand-lookup & Chrome Extension Forever-Links workflow (deliberately excluded from bulk catalog sums under SwipeHarbor's fail-closed honesty policy) and paired with Mirvio's canonical Meta Feed (`4:5`, `79.0%` safe area) and Instagram Reels (`9:16`, `39.7%` safe area) production specs.
3. **Landing-page architecture diverges sharply between cold native clicks and high-intent video/social clicks — and search-arbitrage noise contaminates unfiltered benchmarks.**
   - Across `3,817` Classifier v4-verified regulated-vertical funnels (`final_expense`, `medicare`, `mass_tort`), **`43.6%` (`1,665`) are AFD/RSOC search-arbitrage feed landers** rather than genuine Direct-Response / Pay-Per-Call offers (`56.4%`, `2,152`). In **Medicare**, search arbitrage actually outnumbers genuine DR/PPC funnels (`1,199` vs. `1,051`, or `53.3%` arbitrage).
4. **Top DR vertical concentration shows high resighting persistence in Health, Apps, Wealth, and Benefits.**
   - In NewsBreak's trailing 7-day velocity slice (`2026-12-15`), **Health** leads all named verticals (`689` active ads across `229` distinct advertisers, averaging `133.78` resightings per ad), followed by **Ecommerce** (`177` ads / `114` advertisers), **Apps** (`125` ads / `519.56` avg resightings), and **Wealth** (`100` ads / `101.28` avg resightings). Across NewsBreak + Rumble combined, the **BizOpp & Make Money Online** corpus totals **`2,640` verified assets** (`2,100` NewsBreak creatives across `1,011` advertisers + `540` spoken Rumble video transcripts).

---

## 1. Cross-Network Creative Mix & Video vs. Static Share (`762,267` Ads)

All counts below come directly from SwipeHarbor's fail-closed production views (`swipeharbor_ad_catalog_counters` and `swipeharbor_admin_ingest_daily`) verified at `2026-12-15T16:01:37.394Z`.

| Network | Channel | Total Indexed Ads | Share of Index | New Ads (7d) | Video Creatives | Static Image Creatives | Pending Classification | Video Share | Static Share | Network Hub |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **Taboola** | Native | 236,244 | 31.0% | 46,436 | 131 | 236,113 | 0 | 0.1% | 99.9% | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| **MGID** | Native | 193,026 | 25.3% | 51,185 | 0 | 193,026 | 0 | 0.0% | 100.0% | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| **YouTube** | Video / Social | 114,160 | 15.0% | 31,867 | 75,107 | 0 | 39,053 | 65.8% | 0.0% | [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| **Outbrain** | Native | 80,199 | 10.5% | 31,502 | 0 | 80,199 | 0 | 0.0% | 100.0% | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| **RevContent** | Native | 54,546 | 7.2% | 13,204 | 0 | 54,546 | 0 | 0.0% | 100.0% | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| **Dianomi** | Native (Finance) | 35,872 | 4.7% | 4,263 | 0 | 35,872 | 0 | 0.0% | 100.0% | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| **NewsBreak** | Native (Feed) | 28,070 | 3.7% | 1,529 | 13,841 | 14,215 | 14 | 49.3% | 50.6% | [`/newsbreak-ad-spy`](https://swipeharbor.com/newsbreak-ad-spy) |
| **SmartNews** | Native | 8,329 | 1.1% | 491 | 0 | 8,329 | 0 | 0.0% | 100.0% | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| **MSN Native** | Native | 5,792 | 0.8% | *newly indexed* | 0 | 5,792 | 0 | 0.0% | 100.0% | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| **Rumble** | Video / Social | 4,186 | 0.5% | 74 | 3,539 | 647 | 0 | 84.5% | 15.5% | [`/rumble-ad-spy`](https://swipeharbor.com/rumble-ad-spy) |
| **Yahoo Native** | Native | 1,843 | 0.2% | *newly indexed* | 0 | 1,843 | 0 | 0.0% | 100.0% | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| **Meta (FB / IG)** | Social + Native | *Supplemental tracking* | — | *Brand Lookup & Ext.* | *Tracked* | *Tracked* | — | — | — | [`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy) |
| **Total (`11` Live Indexed)** | **All** | **762,267** | **100.0%** | **180,551** | **92,618** | **630,582** | **39,067** | **12.2%** | **82.7%** | [`/benchmarks`](https://swipeharbor.com/benchmarks) |

### Channel-Level Rollup: Native vs. Video

| Channel Cohort | Networks Included | Total Ads | Index Share | Static Image | Video | Static Share | Video Share |
|---|---|---:|---:|---:|---:|---:|---:|
| **Native (All 9)** | Taboola, MGID, Outbrain, RevContent, Dianomi, NewsBreak, SmartNews, MSN Native, Yahoo Native | **643,921** | 84.5% | 629,935 | 13,972 | **97.8%** | **2.2%** |
| **Native (Widget-Only 8)** | Taboola, MGID, Outbrain, RevContent, Dianomi, SmartNews, MSN Native, Yahoo Native | **615,851** | 80.8% | 615,720 | 131 | **99.98%** | **0.02%** |
| **Native (Hybrid Feed)** | NewsBreak | **28,070** | 3.7% | 14,215 | 13,841 | **50.6%** | **49.3%** |
| **Video / Social (Indexed 2)** | YouTube, Rumble *(+ Meta tracked via Brand Lookup)* | **118,346** | 15.5% | 647 | 78,646 | **0.5%** | **66.5%** *(33.0% YT pending)* |

### Key Takeaway for Media Buyers
- **Creative refresh velocity is highest on MGID and Taboola:** Together, MGID (`51,185` new ads / 7d) and Taboola (`46,436` new ads / 7d) generated **`54.1%` (`97,621 / 180,551`)** of all fresh cross-network ad captures in the trailing week, followed by YouTube (`31,867`, `17.6%`) and Outbrain (`31,502`, `17.4%`).
- **NewsBreak is the bridge channel between Paid Social and Classic Native:** Because `49.3%` of NewsBreak creatives are playable video (`13,841` of `28,070`), direct-response teams porting winning Meta/TikTok/YouTube hooks into native traffic see the lowest format friction on [NewsBreak](https://swipeharbor.com/newsbreak-ad-spy) before translating winning hooks into static thumbnail + headline pairs for [Taboola](https://swipeharbor.com/taboola-ad-spy), [Outbrain](https://swipeharbor.com/outbrain-ad-spy), MGID, MSN Native, and Yahoo Native.

---

## 2. Trailing 7-Day Daily Capture Velocity (`Dec 9 – Dec 15, 2026`)

| UTC Day | MGID | Taboola | YouTube | Outbrain | RevContent | Dianomi | NewsBreak | SmartNews | Rumble | Total New Ads |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `2026-12-15` *(partial)* | 4,261 | 3,830 | 960 | 2,606 | 579 | 53 | 115 | 81 | 4 | **12,489** |
| `2026-12-14` | 5,434 | 4,308 | 2,977 | 3,241 | 1,255 | 117 | 146 | 83 | 9 | **17,570** |
| `2026-12-13` | 5,320 | 3,495 | 3,967 | 3,571 | 1,204 | 162 | 132 | 79 | 11 | **17,941** |
| `2026-12-12` | 7,256 | 4,443 | 8,569 | 3,495 | 1,329 | 256 | 141 | 43 | 3 | **25,535** |
| `2026-12-11` | 11,556 | 6,715 | 14,233 | 6,363 | 2,521 | 587 | 258 | 54 | 16 | **42,303** |
| `2026-12-10` | 8,043 | 12,005 | 453 | 5,543 | 2,329 | 836 | 340 | 69 | 16 | **29,634** |
| `2026-12-09` | 9,315 | 11,640 | 708 | 6,683 | 3,987 | 2,252 | 397 | 82 | 15 | **35,079** |
| **7-Day Total** | **51,185** | **46,436** | **31,867** | **31,502** | **13,204** | **4,263** | **1,529** | **491** | **74** | **180,551** |

*(MSN Native and Yahoo Native entered the live index during Dec 2026 with `5,792` and `1,843` total creatives respectively across `115` MSN Native and `117` Yahoo Native enabled publisher placements.)*

---

## 3. VSL vs. Advertorial vs. Direct-Checkout Landing Patterns

SwipeHarbor's **Classifier v4** and **Wave 8 destination fingerprinting** enforce a strict boundary between upstream **Auction Creatives** and downstream **Destination Funnel Architecture**, tracing HTTP redirect chains from publisher widgets through tracker hops to final landing pages:

### A. Strict Taxonomy: Auction `Video Ad` vs. Destination `VSL`
- **Auction `Video Ad`:** Short- to mid-form in-feed/in-stream creatives served on YouTube (`75,107` confirmed video), NewsBreak (`13,841` video), Rumble (`3,539` video), and Taboola (`131` video). Engineered for a 0–5s scroll-stop hook and click-through.
- **Destination `VSL` (Video Sales Letter):** Long-form persuasive conversion videos embedded on destination landing pages (fingerprinted across VTurb, Vidalytics, Wistia, Vimeo, and HLS players) or served directly as long-form Rumble spoken spots (`13,374` timed Rumble transcripts, **`82.9s` mean duration**).
- **Where VSLs dominate:** High-AOV Health/Nutra (blood sugar, joint pain, neuropathy, GLP-1), Wealth/Financial newsletters, and BizOpp (`540` spoken Rumble transcripts out of `2,640` verified BizOpp assets) pair YouTube/Rumble video clicks or advertorial-bridge clicks with long-form VSL landers backed by ClickBank, BuyGoods, Digistore24, CheckoutChamp, or Whop checkout rails.

### B. Advertorial & Quiz Presell Bridges vs. Direct-Checkout Landers
- **Cold Native Feeds ([Taboola](https://swipeharbor.com/taboola-ad-spy), [Outbrain](https://swipeharbor.com/outbrain-ad-spy), MGID, RevContent, MSN Native, Yahoo Native, SmartNews, Dianomi):** Cold publisher-widget clicks rarely convert straight to a product cart. Observed surviving native creatives route clicks through HTTP tracker hops onto **editorial advertorials, listicles, or interactive qualification quizzes** before handing qualified traffic to a VSL, inbound call-center lander (Ringba / Retreaver), or checkout page.
- **Social & Hybrid Feeds ([Meta](https://swipeharbor.com/meta-ad-spy), [NewsBreak](https://swipeharbor.com/newsbreak-ad-spy), YouTube):** Higher-intent video viewers and retargeting cohorts more frequently route directly to **direct-checkout PDP/bundle offers** (Shopify, CheckoutChamp, Whop) or **direct-to-VSL** landers, cutting one bridge hop while demanding tighter 0–5s video hooks and safe-zone compliance.

### C. Regulated Verticals: Genuine Direct-Response / Pay-Per-Call vs. Search Arbitrage (Classifier v4)

Unfiltered native ad spies mix genuine Direct-Response / Pay-Per-Call campaigns with parked AFD/RSOC search-arbitrage feed landers, distorting vertical benchmarks. SwipeHarbor Classifier v4 isolates primary offers from target audiences (for example, classifying a GLP-1 offer aimed at seniors under `glp1_weight_loss` rather than `medicare`, and separating local PI law firms from national `mass_tort` intake funnels):

| Regulated Vertical | Direct-Response / Pay-Per-Call | Search Arbitrage (AFD/RSOC) | Total Classified | Genuine DR / PPC Share | Swipe Hub |
|---|---:|---:|---:|---:|---|
| **Final Expense** | 214 | 27 | 241 | **88.8%** | [`/ads/final-expense`](https://swipeharbor.com/ads/final-expense) |
| **Mass Torts** | 887 | 439 | 1,326 | **66.9%** | [`/ads/mass-torts`](https://swipeharbor.com/ads/mass-torts) |
| **Medicare** | 1,051 | 1,199 | 2,250 | **46.7%** | [`/ads/medicare`](https://swipeharbor.com/ads/medicare) |
| **Combined (3 Verticals)** | **2,152** | **1,665** | **3,817** | **56.4%** | [`/tools/funnel-audit`](https://swipeharbor.com/tools/funnel-audit) |

---

## 4. Top Direct-Response Verticals & Resighting Persistence

From SwipeHarbor's live trailing 7-day NewsBreak vertical velocity view (`2026-12-15T16:01:37.394Z`), high resighting averages highlight where evergreen winning creatives sustain multi-week spend rather than churning in 24 hours:

| Rank | Vertical (`primary_category`) | Active Ads (7d) | Distinct Advertisers (7d) | Avg Resightings / Ad | Commercial Signal |
|---:|---|---:|---:|---:|---|
| 1 | `health` *(top named vertical)* | 689 | 229 | **133.78** | Highest named-vertical scale & sustained longevity (supplements, telehealth, GLP-1, pain relief) |
| 2 | `ecommerce` | 177 | 114 | **58.76** | Broad advertiser count (`114`), faster creative rotation |
| 3 | `apps` | 125 | 73 | **519.56** | Concentrated app-install winners running at high impression persistence |
| 4 | `wealth` | 100 | 50 | **101.28** | Financial publishing, trading, and retirement newsletter funnels |
| 5 | `relationships` | 76 | 55 | **32.95** | Broad advertiser base with rapid hook testing |
| 6 | `insurance` | 37 | 18 | **49.54** | Auto, Medicare, and Final Expense qualification quizzes & call landers |
| 7 | `make_money_online` | 23 | 10 | **98.78** | Paired with `wealth` & `lead_generation` in SwipeHarbor's `2,640`-asset BizOpp corpus |
| 8 | `lead_generation` | 14 | 2 | **33.36** | Concentrated B2C home-services & financial lead-gen funnels |
| 9 | `survival` | 12 | 8 | **25.75** | Prepper, solar generator, and emergency gear offers |
| 10 | `benefits` | 4 | 4 | **3,299.00** | Extreme outlier resighting persistence on senior-benefit / allowance presell funnels |

*(Additional `1,127` active ads in `unknown` across `498` advertisers and `310` in `other` across `113` advertisers reflect pending/general-interest classification in the same 7-day window. See [`newsbreak-category-velocity-7d-2026-12-15.csv`](../newsbreak-category-velocity-7d-2026-12-15.csv).)*

### Cross-Channel BizOpp & VSL Corpus Snapshot (`2026-12-15`)
- **Rumble Spoken Video Ad Transcripts:** **`13,374`** ready timed transcripts (**`82.9s`** mean duration) — explore full script teardowns at [`https://swipeharbor.com/vsl`](https://swipeharbor.com/vsl).
- **BizOpp & MMO Funnel Corpus:** **`2,640`** verified assets (`2,100` classified NewsBreak creatives across `1,011` distinct advertisers + `540` spoken Rumble VSL transcripts) — browse live examples at [`https://swipeharbor.com/ads/bizopp`](https://swipeharbor.com/ads/bizopp).

---

## 5. Cross-Network Creative Adaptation & Safe-Zone Constraints (`Mirvio 12-Network Specs`)

Scaling a winning direct-response creative from Paid Social into Native or VSL placements fails when captions, logos, or CTAs collide with platform UI chrome. Comparing Mirvio's canonical [`/ad-specs.json`](https://mirvio.ai/ad-specs.json) (`schema 2026-12-14.v2`) across all 12 placements shows a **39.3-percentage-point safe-area spread** between the tightest social placement (**Instagram Reels at `39.7%`**) and the roomiest feed placement (**Meta Feed `4:5` at `79.0%`**):

| Placement | Channel | Aspect Ratio | Recommended Resolution | Unobstructed Safe Area % | Free Pre-Flight & Adaptation Tool |
|---|---|---|---:|---:|---|
| **Instagram Reels (9:16)** | Social | `9:16` | `1080×1920` | **39.7%** | [Meta Ad Preview & Safe Zone](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) |
| **YouTube Shorts (9:16)** | Video / Social | `9:16` | `1080×1920` | **60.9%** | [Mirvio Specs (`/specs/youtube-shorts-9x16`)](https://mirvio.ai/specs/youtube-shorts-9x16) |
| **NewsBreak Native Video** | Native (Hybrid) | `9:16` | `1080×1920` | **61.2%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **TikTok (9:16)** | Social | `9:16` | `1080×1920` | **62.3%** | [Mirvio Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) |
| **Yahoo Native** | Native | `16:9` | `1280×720` | **66.6%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **Outbrain Native** | Native | `16:9` | `1280×720` | **67.1%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **YouTube / Rumble VSL (16:9)** | Video / VSL | `16:9` | `1920×1080` | **67.4%** | [Mirvio Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) |
| **MSN Native** | Native | `16:9` | `1920×1080` | **67.6%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **Taboola Native** | Native | `16:9` | `1280×720` | **68.0%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **MGID Native** | Native | `16:9` | `1280×720` | **68.3%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **RevContent Native** | Native | `16:9` | `1280×720` | **69.0%** | [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) |
| **Meta Feed (4:5 & 1:1)** | Social | `4:5` | `1080×1350` | **79.0%** | [Meta Ad Preview & Safe Zone](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) |

---

## 6. Research-to-Production Workflow & Free Resources

Direct-response teams and AI agents can verify every benchmark in this study and convert winning patterns into compliant creative variants using Media Atlas's public surfaces:

- **Live Multi-Network Benchmarks & Open APIs:** [SwipeHarbor Benchmarks](https://swipeharbor.com/benchmarks) · [JSON API](https://swipeharbor.com/api/public/benchmarks.json) · [CSV API](https://swipeharbor.com/api/public/benchmarks.csv)
- **Network Ad Spy Hubs:** [Taboola Ad Spy](https://swipeharbor.com/taboola-ad-spy) · [Outbrain Ad Spy](https://swipeharbor.com/outbrain-ad-spy) · [Meta Ad Spy](https://swipeharbor.com/meta-ad-spy) · [NewsBreak Ad Spy](https://swipeharbor.com/newsbreak-ad-spy) · [MGID Ad Spy](https://swipeharbor.com/mgid-ad-spy) · [RevContent Ad Spy](https://swipeharbor.com/revcontent-ad-spy) · [MSN Native Ad Spy](https://swipeharbor.com/msn-native-ad-spy) · [Yahoo Native Ad Spy](https://swipeharbor.com/yahoo-native-ad-spy) · [YouTube Ad Spy](https://swipeharbor.com/youtube-ad-spy) · [Rumble Ad Spy](https://swipeharbor.com/rumble-ad-spy)
- **Zero-Login Funnel Diagnostics:** [Free Ad Funnel & Landing Page Audit](https://swipeharbor.com/tools/funnel-audit) · [Cross-Network Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup)
- **59 Zero-Upload Browser Creative Tools:** [Mirvio Free Ad Tools](https://mirvio.ai/tools) · [12-Network Ad Specs](https://mirvio.ai/specs) · [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) · [Meta Ad Preview & Safe Zone](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) · [Free Video Ad Audit](https://mirvio.ai/tools/video-ad-audit)

---

## Methodology & Data Integrity Statement

- **Fail-Closed Empirical Counts Only:** Every figure in this study is pulled directly from SwipeHarbor's live Postgres benchmark rollups (`2026-12-15T16:01:37.394Z`) and Mirvio's canonical `/ad-specs.json` manifest (`schema 2026-12-14.v2`). SwipeHarbor never estimates or fabricates competitor ad spend, impressions, CTR, CPC, ROAS, or revenue.
- **Zero PII:** Strictly aggregated network, format, placement, vertical, transcript, and spec counters.
- **Reproducibility:** Query `GET https://swipeharbor.com/api/public/benchmarks.json` or inspect [`benchmarks-2026-12-15.json`](../benchmarks-2026-12-15.json) in this repository. Contact: `contact@mediaatl.as`.
