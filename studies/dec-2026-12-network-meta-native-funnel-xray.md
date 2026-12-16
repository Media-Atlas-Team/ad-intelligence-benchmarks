# December 2026 12-Network Ad Intelligence & Store/Funnel X-Ray Study: Meta-to-Native Domain Overlap, Funnelish/Cartpanda/Shopify Architecture & Format Benchmarks

**Published:** December 16, 2026 (`2026-12-16T20:56:24.322Z`)  
**Publisher:** Media Atlas — [SwipeHarbor](https://swipeharbor.com/) & [Mirvio](https://mirvio.ai)  
**License:** `CC-BY-4.0` (free to quote, cite, or graph with attribution)  
**Canonical Data Sources:** [`benchmarks-2026-12-16.json`](../benchmarks-2026-12-16.json) · [`network-catalog-benchmarks-2026-12-16.csv`](../network-catalog-benchmarks-2026-12-16.csv) · [`newsbreak-category-velocity-7d-2026-12-16.csv`](../newsbreak-category-velocity-7d-2026-12-16.csv) · [`mirvio-ad-specs-2026-12-14.json`](../mirvio-ad-specs-2026-12-14.json) · [Live Benchmarks API](https://swipeharbor.com/api/public/benchmarks.json)

> **Citation:** *Source: December 2026 12-Network Ad Intelligence & Store/Funnel X-Ray Study, SwipeHarbor Live Ad Intelligence Index by Media Atlas (https://swipeharbor.com/benchmarks, verified 2026-12-16).*

---

## Executive Summary

With **Meta (Facebook & Instagram Ads)** promoted into SwipeHarbor's live searchable production index alongside **YouTube**, **NewsBreak**, **Rumble**, and **8 classic native networks**, SwipeHarbor now tracks **12 live ad networks** spanning **`825,257` total indexed creatives** (`610K+` deduplicated creative rows and **`3.6M+` cumulative observed sightings** across **`1,837` enabled native publisher placements** in `13` discovery lanes, with **`205,597` new creatives** captured in the trailing 7 days as of `2026-12-16T20:56:24.322Z`).

Combining SwipeHarbor's 12-network index with **Chrome Extension `v1.8.0` (1-Click Store & Funnel X-Ray)** and **Wave 8 HTTP redirect-chain + checkout/VSL fingerprinting** surfaces four structural findings for direct-response media buyers, ecommerce operators, and creative teams:

1. **Meta (`44.7%` video) and NewsBreak (`49.6%` video) sit directly between static-heavy widget native (`99.98%` static) and long-form video channels (`70.0%+` video):**
   - Across **`33,586` live indexed Meta creatives** ([Meta / Facebook Ad Spy](https://swipeharbor.com/facebook-ad-spy)), the format split is **`55.3%` static image (`18,557`) vs. `44.7%` playable video (`15,029`)**.
   - [NewsBreak](https://swipeharbor.com/newsbreak-ads) (`28,401` indexed creatives) mirrors that balance almost identically at **`50.3%` static (`14,287`) vs. `49.6%` video (`14,100`)**, making it the lowest-friction native expansion channel for winning Meta hooks.
   - The remaining 8 native widget networks (**Taboola**, **MGID**, **Outbrain**, **RevContent**, **Dianomi**, **SmartNews**, **MSN Native**, and **Yahoo Native**) total **`630,844` indexed creatives** and remain **`99.98%` static image** (`131` Taboola video ads; `0` video across the other seven).
2. **`269` live cross-platform affiliate and burner domains are actively running across multiple ad networks simultaneously:**
   - Tracking destination domains after HTTP tracker resolution reveals **`269` live cross-platform domains** operating simultaneously across **Meta**, **Native recommendation feeds**, and **Video channels (YouTube / Rumble)**.
   - Single-network spy tools miss these multi-channel scaling receipts entirely — especially when performance teams rotate clean-front burner domains or swap ad accounts on Meta while maintaining identical advertorial bridges and checkout rails on Taboola, Outbrain, MGID, and NewsBreak.
3. **Off-Shopify direct-response stacks (`Funnelish`, `Cartpanda` / `PagAmerican`, `CheckoutChamp`, `ClickBank`, `BuyGoods`, `Digistore24`, `Ringba`) diverge sharply from standard Shopify DTC funnels:**
   - Standard **Shopify / Shopify Plus** DTC brands dominate Meta retargeting and product-page (PDP) flows, pairing `4:5` / `9:16` UGC video ads with direct-to-PDP or listicle-to-PDP links.
   - High-AOV Nutra, COD/cross-border ecommerce, and dropshipping advertorial operators frequently route cold **Meta + Native** traffic off Shopify onto **Funnelish** and **Cartpanda (`mycartpanda.com` / `pagamerican.com`)** one-page upsell checkouts, or into **advertorial → destination VSL (`VTurb`, `Vidalytics`, `Wistia`) → `ClickBank` / `BuyGoods` / `Digistore24` / `CheckoutChamp`** rails.
4. **Spoken video persuasion and regulated-vertical hygiene require fail-closed separation:**
   - SwipeHarbor indexes **`13,475` timed English spoken transcripts** strictly on **Rumble video ads** (mean duration **`83` seconds** / `83,005 ms`), maintaining a strict taxonomy boundary between upstream auction **Video Ads** and downstream **Destination VSLs**.
   - Across regulated verticals (`final_expense`, `medicare`, `mass_tort`), Classifier v4 separates Primary Offer from Target Audience and isolates **`43.6%` (`1,665 / 3,817`) AFD/RSOC search-arbitrage feed landers** from genuine Direct-Response / Pay-Per-Call campaigns.

---

## 1. Live 12-Network Creative Index & Format Share (`2026-12-16`)

All figures below come directly from SwipeHarbor's fail-closed production views (`swipeharbor_ad_catalog_counters`, `swipeharbor_admin_ingest_daily`, `swipeharbor_newsbreak_ads`, `swipeharbor_ad_transcripts`, and `swipeharbor_meta_ads`) verified at `2026-12-16T20:56:24.322Z` (`825,257` total catalog creatives representing `610K+` deduplicated creative rows and `3.6M+` cumulative sightings).

| Network | Channel | Total Indexed Ads | Share of Index | New Ads (7d) | Video Creatives | Static Image Creatives | Pending Format | Video Share | Static Share | Network Hub |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **Taboola** | Native | 240,138 | 29.1% | 38,690 | 131 | 240,007 | 0 | 0.1% | 99.9% | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| **MGID** | Native | 198,768 | 24.1% | 47,612 | 0 | 198,768 | 0 | 0.0% | 100.0% | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| **YouTube** | Video | 128,212 | 15.5% | 45,211 | 89,159 | 0 | 39,053 | 69.5% | 0.0% | [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| **Outbrain** | Native | 81,637 | 9.9% | 26,257 | 0 | 81,637 | 0 | 0.0% | 100.0% | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| **RevContent** | Native | 55,334 | 6.7% | 10,005 | 0 | 55,334 | 0 | 0.0% | 100.0% | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| **Dianomi** | Native (Finance) | 36,092 | 4.4% | 2,231 | 0 | 36,092 | 0 | 0.0% | 100.0% | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| **Meta (FB & IG)** | Social | 33,586 | 4.1% | 33,585 | 15,029 | 18,557 | 0 | 44.7% | 55.3% | [`/facebook-ad-spy`](https://swipeharbor.com/facebook-ad-spy) |
| **NewsBreak** | Native (Hybrid) | 28,401 | 3.4% | 1,463 | 14,100 | 14,287 | 14 | 49.6% | 50.3% | [`/newsbreak-ads`](https://swipeharbor.com/newsbreak-ads) |
| **SmartNews** | Native | 8,376 | 1.0% | 456 | 0 | 8,376 | 0 | 0.0% | 100.0% | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| **MSN Native** | Native | 8,305 | 1.0% | *indexed* | 0 | 8,305 | 0 | 0.0% | 100.0% | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| **Rumble** | Video | 4,214 | 0.5% | 87 | 3,548 | 666 | 0 | 84.2% | 15.8% | [`/rumble-ad-spy`](https://swipeharbor.com/rumble-ad-spy) |
| **Yahoo Native** | Native | 2,194 | 0.3% | *indexed* | 0 | 2,194 | 0 | 0.0% | 100.0% | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| **Total (`12` Live Networks)** | **All** | **825,257** | **100.0%** | **205,597** | **121,967** | **664,223** | **39,067** | **14.8%** | **80.5%** | [`/benchmarks`](https://swipeharbor.com/benchmarks) |

*(TikTok paid ad library is coming soon and is excluded from all totals under SwipeHarbor's fail-closed policy. YouTube includes `39,053` transparency records awaiting media format classification.)*

### Channel-Level Rollup (`12` Networks)

| Channel Cohort | Networks Included | Total Ads | Index Share | Static Image | Video | Static Share | Video Share |
|---|---|---:|---:|---:|---:|---:|---:|
| **Native (All 9 Feeds)** | Taboola, MGID, Outbrain, RevContent, Dianomi, NewsBreak, SmartNews, MSN Native, Yahoo Native | **659,245** | 79.9% | 645,000 | 14,231 | **97.8%** | **2.2%** |
| **Video (2 Channels)** | YouTube, Rumble | **132,426** | 16.0% | 666 | 92,707 | **0.5%** | **70.0%** *(29.5% YT pending)* |
| **Social (1 Live Feed)** | Meta (Facebook & Instagram) | **33,586** | 4.1% | 18,557 | 15,029 | **55.3%** | **44.7%** |

---

## 2. Cross-Network Affiliate & Burner Domain Overlap (`269` Live Cross-Platform Domains)

A major blind spot in legacy single-network spy tools is treating Meta, YouTube, and Native feeds as isolated silos. In practice, high-volume direct-response operators share landing infrastructure across networks:

- **`269` live cross-platform destination domains** are currently observed running simultaneously across two or more SwipeHarbor networks (Meta, NewsBreak, YouTube, Rumble, Taboola, Outbrain, MGID, RevContent, MSN Native, Yahoo Native, SmartNews, and Dianomi).
- **Typical Meta-to-Native migration pattern:**
  1. **Angle validation on Meta & YouTube (`44.7%` – `69.5%` video):** Operators test spoken hooks (`0–5s`), doctor/journalist-style UGC, and mechanism claims on [Meta](https://swipeharbor.com/facebook-ad-spy) and YouTube to establish front-end CPA viability.
  2. **Hybrid bridge expansion on [NewsBreak](https://swipeharbor.com/newsbreak-ads) (`49.6%` video):** Winning vertical/square video creatives port directly into NewsBreak with minimal re-editing, while static editorial thumbnails test headline click-through rate.
  3. **Scale-out on Classic Native Widgets (Taboola, Outbrain, MGID, RevContent, MSN Native, Yahoo Native):** Proven advertorial pre-sell URLs and burner domains expand onto static widget inventory (`99.98%` static image) behind click trackers (`RedTrack`, `Voluum`, `ClickFlare`, `Keitaro`, `Everflow`, `Binom`) to harvest broad cold traffic without Meta account-ban volatility.
- **Why burner-domain X-Ray matters:** Because advertisers routinely swap Facebook Pages and front-end redirect wrappers while keeping the underlying **landing domain**, **checkout processor**, **pixel ID**, and **VSL player** constant, resolving the final landing domain exposes an advertiser's true omnichannel footprint in one click via SwipeHarbor's [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup), public `/xray/<domain>` dossiers, and [Chrome Extension `v1.8.0`](https://swipeharbor.com/extensions).

---

## 3. Funnelish, Cartpanda & Shopify: Advertorial vs. Destination VSL Stack Patterns

SwipeHarbor's **Chrome Extension `v1.8.0` (1-Click Store & Funnel X-Ray)** and server-side **Funnel Audit** (`https://swipeharbor.com/tools/funnel-audit`) inspect live DOM markers, HTTP redirect chains, script sources, and checkout endpoints across both ecommerce storefronts and direct-response affiliate bridges. Four recurring funnel architectures dominate the 12-network dataset:

| Funnel Archetype | Primary Traffic Sources | Typical Bridge Layer | Observed Checkout & Tracking Stack | Creative Format Profile |
|---|---|---|---|---|
| **1. DTC Storefront Direct-to-PDP / Listicle** | Meta (FB & IG), YouTube, NewsBreak | Direct PDP or 5-reason editorial listicle (`GemPages`, `Replo`, `PageFly`) | **Shopify / Shopify Plus**, Meta Pixel, TikTok Pixel, Google Ads / GTM, `Triple Whale`, `Hyros`, `Klaviyo` | `4:5` Feed & `9:16` Reels/Shorts UGC video + clean static before/after or offer cards |
| **2. Off-Shopify DR Ecom & COD Advertorial** | Meta (FB & IG), Taboola, Outbrain, MGID, NewsBreak | Editorial news-style advertorial or problem/solution story bridge | **Funnelish**, **Cartpanda / PagAmerican (`mycartpanda.com`)**, **CheckoutChamp**, `RedTrack`, `ClickFlare`, `Voluum` | Curiosity-gap native static thumbnails (`16:9`) + problem-agitation `9:16` / `4:5` Meta video hooks |
| **3. Nutra / Wealth / BizOpp Destination VSL** | YouTube, Rumble, Taboola, MGID, RevContent, Meta | Direct-to-VSL or short advertorial bridge leading to gated player | **VTurb**, **Vidalytics**, **Wistia**, **Vimeo / HLS** → **ClickBank**, **BuyGoods**, **Digistore24**, **MaxWeb**, **Whop**, **JVZoo** | Spoken mini-VSLs (`83s` mean across `13,475` Rumble video ad transcripts; `2,673` BizOpp assets) + headline-driven native clicks |
| **4. Regulated Pay-Per-Call & Lead-Gen Quiz** | NewsBreak, Taboola, Outbrain, MSN Native, Yahoo Native, Meta | Interactive zip/age/benefit qualification quiz or advertorial | **Ringba**, **Retreaver**, **TrackDrive**, `Everflow`, `RedTrack`, `LeadProsper` | Urgency/policy-update static native headlines + spoken spokesperson video ads (separated from AFD/RSOC search arbitrage by Classifier v4) |

### Key Takeaway for Competitive Research
Shopify-only store spies miss Patterns #2, #3, and #4 almost entirely. Detecting **Funnelish**, **Cartpanda**, **CheckoutChamp**, **ClickBank**, **BuyGoods**, **Digistore24**, **Ringba**, and embedded **VTurb / Vidalytics** players directly inside [SwipeHarbor's Store & Funnel X-Ray `v1.8.0`](https://swipeharbor.com/extensions) and `/tools/funnel-audit` surfaces the exact conversion mechanics behind scaling non-Shopify campaigns.

---

## 4. NewsBreak 7-Day Vertical Velocity & Rumble Spoken Transcript Corpus (`2026-12-16`)

### NewsBreak 7-Day Named Vertical Velocity (`2026-12-16T20:56:24.322Z`)

| Rank | Primary Category | Active Ads (7d) | Distinct Advertisers (7d) | Avg Resightings / Ad |
|---:|---|---:|---:|---:|
| 1 | `health` *(top named vertical)* | 679 | 244 | **137.10** |
| 2 | `ecommerce` | 172 | 112 | **58.74** |
| 3 | `wealth` | 98 | 51 | **101.37** |
| 4 | `apps` | 89 | 64 | **711.06** |
| 5 | `relationships` | 69 | 50 | **30.20** |
| 6 | `insurance` | 17 | 9 | **8.12** |
| 7 | `survival` | 13 | 10 | **23.00** |
| 8 | `make_money_online` | 11 | 9 | **203.82** |
| 9 | `benefits` | 5 | 4 | **2,637.00** |
| 10 | `bizopp` | 1 | 1 | **21.00** |

*(Additional `978` `unknown` and `244` `other` 7-day creatives are preserved transparently in [`newsbreak-category-velocity-7d-2026-12-16.csv`](../newsbreak-category-velocity-7d-2026-12-16.csv).)*

### Spoken Video Ad Transcript & BizOpp Totals (`2026-12-16`)
- **Rumble Spoken Video Ad Transcripts Ready:** **`13,475`** (mean duration **`83` seconds** / `83,005 ms`; strictly Rumble video ads only).
- **BizOpp & Make Money Online Corpus:** **`2,673` verified assets** (`2,133` classified NewsBreak creatives across `1,019` distinct advertisers + `540` spoken Rumble video ad transcripts).

---

## 5. Adapting Winning Creatives Across All 12 Networks Without Re-Editing From Scratch

Once media buyers identify a scaling creative and funnel stack in [SwipeHarbor](https://swipeharbor.com/), execution speed determines whether a winning angle captures profitable inventory before fatigue sets in. Paired with [Mirvio](https://mirvio.ai) (operated by **Media Atlas**):

- **Pre-flight & Adapt Locally (Zero Upload, Free):** Run any video through [Mirvio's 59 zero-upload browser tools (`ffmpeg.wasm`)](https://mirvio.ai/tools) — including **Meta Ad Preview & Safe Zone** (`79.0%` safe area on Meta Feed `4:5` vs. `39.7%` on Instagram Reels `9:16`), **Social-to-Native Ad Adapter** (converting Meta/YouTube winners into `16:9` thumbnails and copy limits for NewsBreak, Taboola, Outbrain, MGID, RevContent, MSN Native, and Yahoo Native), **Free Video Ad Audit**, **Video Masher**, and **Script Diff**.
- **Batch Scale via Cloud Workers & Hosted MCP (`v1.2.0`):** Use [Mirvio Cloud Video & Audio Tools](https://mirvio.ai/pricing) (5 free cloud outputs with no card; Starter `$20/mo`, Pro `$49/mo`, Studio `$99/mo`, or the `$149/mo` All-Access Bundle with SwipeHarbor Pro) and its **8-tool Hosted MCP server** (`ai.mirvio/cloud-video-tools@1.2.0`) for smart reframe, metadata/hash replacement, Creative Mesh (Hook × Body × CTA), Audio Mesh, and `prepare_swipeharbor_remake_plan`.

---

## Explore Live Data, Free Tools & Migration Playbooks

### SwipeHarbor (12-Network Ad Intelligence & Store/Funnel X-Ray)
- **Platform Home:** [swipeharbor.com](https://swipeharbor.com/)
- **Meta & Native Spy Hubs:** [Facebook / Meta Ad Spy (`/facebook-ad-spy`)](https://swipeharbor.com/facebook-ad-spy) · [NewsBreak Ads (`/newsbreak-ads`)](https://swipeharbor.com/newsbreak-ads) · [Live 12-Network Benchmarks (`/benchmarks`)](https://swipeharbor.com/benchmarks)
- **Chrome Extension `v1.8.0` (Store & Funnel X-Ray):** [swipeharbor.com/extensions](https://swipeharbor.com/extensions) · [Chrome Web Store](https://chromewebstore.google.com/detail/swipeharbor-save-ads-and/amhpaiflbdngkpenmdlbdchgkfkfilka)
- **Switch Playbooks & Plans:** [Competitor Migration Playbooks (`/switch`)](https://swipeharbor.com/switch) · [Plans & `$0` 3-Day Free Pro Trial (`/plans`)](https://swipeharbor.com/plans)
- **Hosted MCP (`v1.4.1`, 13 tools):** [swipeharbor.com/mcp](https://swipeharbor.com/mcp) · [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp)

### Mirvio (59 Zero-Upload Video Ad Tools & Cloud Creative MCP)
- **Platform Home:** [mirvio.ai](https://mirvio.ai)
- **59 Free Browser Tools & Specs:** [mirvio.ai/tools](https://mirvio.ai/tools) · [12-Network Ad Specs (`/specs`)](https://mirvio.ai/specs) · [Live JSON (`/ad-specs.json`)](https://mirvio.ai/ad-specs.json)
- **Switch Playbooks & Pricing:** [Mirvio Migration Playbooks (`/switch`)](https://mirvio.ai/switch) · [Pricing & Free 5 Cloud Outputs (`/pricing`)](https://mirvio.ai/pricing)
- **Hosted MCP (`v1.2.0`, 8 tools) & Extension:** [mirvio.ai/mcp](https://mirvio.ai/mcp) · [Mirvio Downloader `v1.7.0`](https://chromewebstore.google.com/detail/mirvio-downloader/dehkebdjcfhiflbbefoffldchgkfinne)

---

## Methodology, Evidence Boundaries & License

- **Fail-Closed Reporting:** All network, format, daily ingest, transcript, and vertical velocity figures are read directly from SwipeHarbor's live Postgres benchmark views without estimated ad spend, synthetic multipliers, or fallback approximations.
- **Evidence Boundaries:** Sightings, resightings, and observation dates reflect when SwipeHarbor observed an ad; they do not claim continuous delivery, spend, conversions, or ROAS.
- **Zero PII:** Strictly aggregated network, domain-overlap, format, vertical, and tech-stack counts.
- **License:** `CC-BY-4.0` — Published by **Media Atlas** (`contact@mediaatl.as`).
