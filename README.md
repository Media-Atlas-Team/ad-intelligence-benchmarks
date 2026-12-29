# 2027 Open Ad Intelligence & Market Benchmarks (SwipeHarbor / Media Atlas)

Aggregated, PII-free empirical **ad intelligence benchmarks, cross-network vertical distributions, full-funnel AppLovin / Axon DTC rankings, US insurance sub-vertical breakdowns, and multi-network spoken video-ad transcript indexes** across **13 live ad networks** (**`1,149,833`** canonical observed creatives — **`1.77M+`** indexed multi-network creatives / **`1.78M+`** observed ad records across `1.049M` indexed Meta records, `1.78M+` AppLovin sightings, `1.52M+` NewsBreak observations, `1,255,186` unified 12-network catalog records, and `772.3K+` Native catalog executions — plus **`3,404`** published spoken video transcripts across **4 networks** and **`17,724`** ready Rumble transcript executions, verified `2026-12-28T14:37:32Z`) measured directly from [SwipeHarbor](https://swipeharbor.com)'s live production index and paired with [Mirvio](https://mirvio.ai)'s canonical 13-placement paid video & native ad specs ([`/ad-specs.json`](https://mirvio.ai/ad-specs.json) · [`/specs/applovin-axon-video`](https://mirvio.ai/specs/applovin-axon-video)).

> **Evidence Boundary (Fail-Closed Observation Policy):** Every number in this repository is a strictly observed count of creatives, sightings, format splits, verified click-through/uncloaked destinations, host apps, Axon pixel detections, spoken transcripts, or response-level eCPM hints from SwipeHarbor's live production index. SwipeHarbor never estimates or fabricates advertiser spend, impressions, CTR, CPC, CPL, conversions, or ROAS. TikTok is not covered by SwipeHarbor.

---

## Official CC-BY-4.0 Attribution Template

All datasets in this repository are published under **CC-BY-4.0** — free to cite, chart, quote, or ingest into AI research pipelines with attribution:

```text
Source: SwipeHarbor / Media Atlas 2027 Open Ad Intelligence Benchmarks (https://swipeharbor.com)
```

---

## 2027 Open Benchmark Datasets (`datasets/` & `data/` — Latest Live Index Verified `2026-12-28`)

Every dataset is published in both machine-readable **JSON** and flat **CSV** with direct raw GitHub URLs:

| Dataset | Scope (`2026-12-28` Live Snapshot / Deep-Dive Snapshots) | Raw JSON URL | Raw CSV URL | Live Hub / Tool |
|---|---|---|---|---|
| **0. Latest 5-Pillar Live Index** | `1,149,833` canonical ads (`1,255,186` unified 12-network catalog records / `1.77M+` total indexed ads across `13` live networks: `53,814` AppLovin / `19,400` Web DTC · `357,581` Meta canonical / `1,049,006` indexed Meta records · `234,560` YouTube · `31,589` NewsBreak · `467,980` canonical / `772,355` executions across `8` separate Native feeds · `3,404` spoken video transcripts across `4` networks · `17,724` ready Rumble transcript executions) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv) | [`/state-of-direct-response-ads-2027`](https://swipeharbor.com/state-of-direct-response-ads-2027) |
| **0b. Dec 28 Live Catalog Feed** | Exact `/api/public/benchmarks.json` snapshot (`2026-12-28T14:37:32Z`): `1,255,186` unified 12-network catalog executions (`902,277` image [71.9%] · `312,964` video [24.9%] · `39,945` unknown [3.2%]), `+253,565` 7-day ingest, daily 7d series, and category velocity | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/benchmarks-2026-12-28.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/network-catalog-benchmarks-2026-12-28.csv) | [`/benchmarks`](https://swipeharbor.com/benchmarks) |
| **1. 2027 AppLovin / Axon DTC Index** | `53,814` live MAX SDK creatives · `19,400` Web DTC creatives (`36.0%`) across `1,548` domains · `1,722` Axon pixel brands detected across `7,925` scanned domains (`21.7%` adoption) · `647` published Web DTC spoken transcripts · Top 30 Web DTC domains + all 15 Wave 10 brand dossiers (Dec 25 deep-dive file) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.csv) | [`/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker) · [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| **2. 2027 US Insurance Ad Index** | `54,313` canonical insurance creatives (`88,168` sighting-level records, Dec 25 deep-dive) across all `13` live networks & `5` core pillars: Auto (`32,608`), Health/Medicare (`3,831`), Life/Final Expense (`3,108`), Warranty/Business (`2,247`), Home (`1,175`), General/Multi-Line (`11,344`) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.csv) | [`/insurance-ads`](https://swipeharbor.com/insurance-ads) |
| **3. 2027 Cross-Network & Vertical Distribution** | All `13` live networks broken out across all **5 Core Pillars** separately (`NewsBreak`, `AppLovin / Axon`, `Facebook / Meta`, `Google / YouTube`, and `8` separate `Native` feeds) + `Rumble` (`1,149,833` live canonical creatives as of `2026-12-28`; Dec 25 vertical breakdown file) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.csv) | [`/brand-ad-lookup`](https://swipeharbor.com/brand-ad-lookup) · [`/benchmarks`](https://swipeharbor.com/benchmarks) |
| **4. 2027 Multi-Network Video Transcript & VSL Index** | **`3,404` published timed English spoken video transcripts across 4 networks (`17,724` ready Rumble executions as of `2026-12-28`)**: `Rumble` (`1,922`), `NewsBreak` (`649`), `AppLovin Web DTC` (`647`), and `YouTube` (`186` from archived video creatives; `234,560` total YT ads w/ `194,629` playable video ads) + verified opening spoken hooks | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.csv) | [`/vsl`](https://swipeharbor.com/vsl) · [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| **5. 2027 Cross-Platform Affiliate Funnels Index** | **`2,207,785`** multi-network executions (`68,713` explicit affiliate-hop chains, `104,559` advertorials, `60,006` quizzes, `13,777` VSLs, `44,619` unique offer domains & `6,402` lander bridges across 11 feeds + NewsBreak & AppLovin): Yahoo Native (`37.34%`), Rumble (`21.65%`), RevContent (`20.73%`), SmartNews (`13.32%`), Outbrain (`7.33%`), Meta (`22,851` hops) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-platform-affiliate-funnels.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-platform-affiliate-funnels.csv) | [`/reports/affiliate-funnels-2027`](https://swipeharbor.com/reports/affiliate-funnels-2027) |
| **6. 2027 YouTube Video & VSL Ads Index** | **`235,515`** live YouTube creatives (`235,595` executions, `97.84%` resolved offer-domain coverage, `10,121` quiz funnels, `2,417` VSL funnels) paired with Mirvio's browser-first Video Editor (`/editor`) & 4-channel bulk launch specs | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-youtube-ads-benchmark.json) | — | [`/reports/youtube-ads-2027`](https://swipeharbor.com/reports/youtube-ads-2027) · [`mirvio.ai/features/video-editor`](https://mirvio.ai/features/video-editor) |

### Direct Raw URLs (Copy-Paste for Scripts, Notebooks & AI Agents)

- **Latest 5-Pillar Live Index (`2026-12-29T15:57:42.119Z` — `1,355,541` Live 13-Network Canonical Creatives):**
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/benchmarks-2026-12-29.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/network-catalog-benchmarks-2026-12-29.csv`
  - Q1 2027 5-Pillar Velocity Benchmark: `https://swipeharbor.com/blog/q1-2027-five-pillar-ad-velocity-benchmark`
- **Previous Snapshot (`2026-12-28T14:37:32Z`):**
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/benchmarks-2026-12-28.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/network-catalog-benchmarks-2026-12-28.csv`
- **Free Zero-Login Brand & Pixel Lookup Tools:**
  - `https://swipeharbor.com/tools/applovin-axon-checker` *(check any brand domain for AppLovin Axon pixel + live creatives)*
  - `https://swipeharbor.com/brand-ad-lookup` *(cross-network 5-pillar ad lookup for any brand domain)*
- **Canonical 2027 Hub & Live JSON API:**
  - `https://swipeharbor.com/state-of-direct-response-ads-2027`
  - `https://swipeharbor.com/api/public/benchmarks/2027`
- **Full 2027 Deep-Dive Datasets (`datasets/`):**
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.csv`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.csv`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.csv`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.csv`

---

## Five Core Ad Intelligence Pillars (Broken Out Separately — `2026-12-28`)

SwipeHarbor tracks all **5 core direct-response pillars** separately alongside Rumble spoken VSLs (`13` live searchable ad networks total; **`1,149,833`** canonical creatives, **`1,255,186`** unified 12-network catalog executions, **`1.77M+`** total indexed multi-network creatives, and **`3,404`** published spoken video transcripts across `4` networks, verified `2026-12-28T14:37:32Z`):

| # | Core Pillar | Included Live Networks | Canonical Creatives (`2026-12-28`) | Share | Published Spoken Transcripts | Live Hub |
|---:|---|---|---:|---:|---:|---|
| 1 | **NewsBreak** | `newsbreak` *(1,522,010+ observations; `16,477` video / `15,098` image; 68.2% e-commerce video share)* | **31,589** | 2.7% | **649** | [`/newsbreak-ad-spy`](https://swipeharbor.com/newsbreak-ad-spy) |
| 2 | **AppLovin / Axon** | `applovin` *(MAX SDK + Axon Pixel Radar; `19,400` Web DTC across `1,548` domains; `1,782,944` sightings)* | **53,814** | 4.7% | **647** | [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| 3 | **Facebook / Meta** | `meta` *(Facebook & Instagram Canonical; `1,049,006` indexed Meta records / `1,001,350+` live active sightings)* | **357,581** | 31.1% | 0 | [`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy) |
| 4 | **Google / YouTube** | `youtube` *(YouTube In-Stream & Shorts; `194,629` playable video ads; `+34,265` 7d)* | **234,560** | 20.4% | **186** | [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| 5 | **Native (8 Separate US Feeds)** | `mgid`, `taboola`, `outbrain`, `msn_native`, `revcontent`, `yahoo_native`, `dianomi`, `smartnews` *(`772,355` live catalog executions)* | **467,980** | 40.7% | 0 | [`/blog/newsbreak-vs-taboola-outbrain-mgid-2027`](https://swipeharbor.com/blog/newsbreak-vs-taboola-outbrain-mgid-2027) |
| — | **Spoken Video / VSL** | `rumble` *(Timed English Spoken Transcripts; `17,724` ready executions)* | **4,309** | 0.4% | **1,922** | [`/vsl`](https://swipeharbor.com/vsl) |
| | **Total (13 Live Networks)** | **All 13 Live Networks** | **1,149,833** | **100.0%** | **3,404** | [`/state-of-direct-response-ads-2027`](https://swipeharbor.com/state-of-direct-response-ads-2027) |

### Native Pillar Network-by-Network Breakdown (8 Separate Live US Native Feeds — `2026-12-28`)

| Native Network | Canonical Creatives (`2026-12-28`) | Live Catalog Executions (`2026-12-28`) | 7d New Ingest | Top Observed Verticals (Audit) | Live Hub |
|---|---:|---:|---:|---|---|
| **MGID** | 210,868 | 217,443 | +5,987 | Health · Ecommerce · Insurance | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| **Taboola** | 90,188 | 278,083 | +22,926 | Health · Ecommerce · Lead Gen | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| **Outbrain / Teads** | 69,279 | 101,800 | +11,408 | Health · Ecommerce · Wealth | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| **MSN Native** | 48,431 | 48,431 | +30,616 | Ecommerce · Wealth · Insurance | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| **RevContent** | 27,710 | 66,506 | +7,289 | Ecommerce · Health · Benefits | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| **Yahoo Native** | 11,341 | 13,100 | +7,675 | Relationships · Health · Insurance | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| **Dianomi** | 8,354 | 37,420 | +857 | Wealth · Finance · Insurance | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| **SmartNews** | 1,809 | 9,572 | +777 | Health · Ecommerce · Lead Gen | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| **Native Subtotal (8 Feeds)** | **467,980** | **772,355** | **+87,535** | — | [`/blog/newsbreak-vs-taboola-outbrain-mgid-2027`](https://swipeharbor.com/blog/newsbreak-vs-taboola-outbrain-mgid-2027) |

---

## 15 Flagship 2027 Brand Ad Dossiers (Wave 10 — Verified Live Neon Data)

Every dossier below pairs verified 5-pillar creative counts with Axon pixel detections, verbatim spoken video-ad hooks (where transcribed), and zero-login interactive lookup links:

| # | Brand | Domain | 2027 Brand Dossier | Free Axon Checker | Cross-Network Lookup |
|---:|---|---|---|---|---|
| 1 | **Musely** | `musely.com` | [`/blog/musely-ads-2027`](https://swipeharbor.com/blog/musely-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=musely.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=musely.com) |
| 2 | **HelloFresh** | `hellofresh.com` | [`/blog/hellofresh-ads-2027`](https://swipeharbor.com/blog/hellofresh-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=hellofresh.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=hellofresh.com) |
| 3 | **Thuma** | `thuma.co` | [`/blog/thuma-ads-2027`](https://swipeharbor.com/blog/thuma-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=thuma.co) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=thuma.co) |
| 4 | **Jones Road Beauty** | `jonesroadbeauty.com` | [`/blog/jones-road-beauty-ads-2027`](https://swipeharbor.com/blog/jones-road-beauty-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=jonesroadbeauty.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=jonesroadbeauty.com) |
| 5 | **HexClad** | `hexclad.com` | [`/blog/hexclad-ads-2027`](https://swipeharbor.com/blog/hexclad-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=hexclad.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=hexclad.com) |
| 6 | **Quince** | `quince.com` | [`/blog/quince-ads-2027`](https://swipeharbor.com/blog/quince-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=quince.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=quince.com) |
| 7 | **Guardio** | `guard.io` | [`/blog/guardio-ads-2027`](https://swipeharbor.com/blog/guardio-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=guard.io) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=guard.io) |
| 8 | **Factor75** | `factor75.com` | [`/blog/factor75-ads-2027`](https://swipeharbor.com/blog/factor75-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=factor75.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=factor75.com) |
| 9 | **Nectar Sleep** | `nectarsleep.com` | [`/blog/nectar-sleep-ads-2027`](https://swipeharbor.com/blog/nectar-sleep-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=nectarsleep.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=nectarsleep.com) |
| 10 | **Eight Sleep** | `eightsleep.com` | [`/blog/eight-sleep-ads-2027`](https://swipeharbor.com/blog/eight-sleep-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=eightsleep.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=eightsleep.com) |
| 11 | **Wayfair** | `wayfair.com` | [`/blog/wayfair-ads-2027`](https://swipeharbor.com/blog/wayfair-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=wayfair.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=wayfair.com) |
| 12 | **BugMD Vamoose** | `bugmd.com` | [`/blog/bugmd-vamoose-ads-2027`](https://swipeharbor.com/blog/bugmd-vamoose-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=bugmd.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=bugmd.com) |
| 13 | **Comparisons.org** | `comparisons.org` | [`/blog/comparisons-org-ads-2027`](https://swipeharbor.com/blog/comparisons-org-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=comparisons.org) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=comparisons.org) |
| 14 | **HomeBuddy** | `homebuddy.com` | [`/blog/homebuddy-ads-2027`](https://swipeharbor.com/blog/homebuddy-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=homebuddy.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=homebuddy.com) |
| 15 | **The Farmer's Dog** | `thefarmersdog.com` | [`/blog/the-farmers-dog-ads-2027`](https://swipeharbor.com/blog/the-farmers-dog-ads-2027) | [Check Axon](https://swipeharbor.com/tools/applovin-axon-checker?domain=thefarmersdog.com) | [Lookup](https://swipeharbor.com/brand-ad-lookup?domain=thefarmersdog.com) |

---

## Snapshot Highlights (`2026-12-28`)

### 1. AppLovin / Axon DTC Index (`53,814` Live Creatives · `19,400` Web DTC)
- **Live Scale:** `53,814` observed MAX SDK creatives (`1,782,944` total sightings across `2,549` host apps; `19,400` Web DTC & e-commerce creatives — `36.0%` across `1,548` domains), **`1,722` verified Axon pixel brands across `7,925` scanned domains (`21.7%` adoption)**, and **`647` published Web DTC spoken video-ad transcripts**.
- **Full-Funnel Capture on Web DTC (Dec 24 Deep-Dive Sample, `7,539` creatives):** `100.0%` click-through URL capture, `99.6%` (`7,510/7,539`) uncloaked final destination URL, and `84.1%` (`6,339/7,539`) captured landing page titles.
- **Zero-Login Checker:** Check any brand domain instantly at [`swipeharbor.com/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker).

### 2. US Insurance Ad Index (`54,313` Canonical · `88,168` Sighting-Level Across 13 Networks — Dec 25 Deep-Dive)
- **Sub-Vertical Split (Canonical):** Auto Insurance `32,608` (`60.0%`) · Health & Medicare `3,831` (`7.1%`) · Life & Final Expense `3,108` (`5.7%`) · Auto Warranty & Commercial/Business `2,247` (`4.1%`) · Home Insurance `1,175` (`2.2%`) · General/Multi-Line & Travel `11,344` (`20.9%`).
- **Core Pillar Split (Canonical):** Native (8 networks) `29,886` (`55.0%`) · Facebook/Meta `15,343` (`28.2%`; `49,198` sighting-level records) · Google/YouTube `8,082` (`14.9%`) · NewsBreak `777` (`1.4%`) · Rumble `116` (`0.2%`) · AppLovin/Axon Web DTC `109` (`0.2%`).

### 3. Multi-Network Video Transcript & VSL Index (`3,404` Published Spoken Transcripts Across 4 Networks)
- **Live 4-Network Coverage (`2026-12-28T14:37:32Z`):** Timed English spoken video-ad transcripts with full-text search are live across **4 networks**:
  - **Rumble:** `1,922` grouped published transcripts (`4,309` canonical ads; `17,724` ready transcript executions verified live `2026-12-28`, `79.1s` avg duration)
  - **NewsBreak:** `649` published transcripts (`31,589` canonical ads; `1,522,010+` observations) — covering top-observation direct-response video ads including BugMD Vamoose and RelieveX
  - **AppLovin Web DTC:** `647` published transcripts (`53,814` total / `19,400` Web DTC ads) — covering flagship scaling DTC brands including Thuma, Nectar Sleep, Musely, Factor75, Guardio, HelloFresh, Quince, HexClad, Jones Road Beauty, and AirDoctor
  - **Google / YouTube:** `186` published transcripts from archived video creatives (`234,560` total YouTube ads with `194,629` playable video ads)

---

## Live Benchmarks, Ad Specs, Hosted MCP Servers & Pricing

- **SwipeHarbor Live Hubs & Free Tools:**
  - 2027 State of Direct-Response Ads: [`https://swipeharbor.com/state-of-direct-response-ads-2027`](https://swipeharbor.com/state-of-direct-response-ads-2027) · JSON API: [`https://swipeharbor.com/api/public/benchmarks/2027`](https://swipeharbor.com/api/public/benchmarks/2027)
  - Free AppLovin Axon Checker: [`https://swipeharbor.com/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker)
  - Free Cross-Network Brand Ad Lookup: [`https://swipeharbor.com/brand-ad-lookup`](https://swipeharbor.com/brand-ad-lookup)
  - Live Benchmarks: [`https://swipeharbor.com/benchmarks`](https://swipeharbor.com/benchmarks) · AppLovin Hub: [`https://swipeharbor.com/applovin-ads`](https://swipeharbor.com/applovin-ads) · Insurance Hub: [`https://swipeharbor.com/insurance-ads`](https://swipeharbor.com/insurance-ads)
  - LLM Reference: [`https://swipeharbor.com/llms.txt`](https://swipeharbor.com/llms.txt)
- **Mirvio Paid Ad Specs & Creative Tools:**
  - Canonical Ad Specs JSON: [`https://mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json)
  - AppLovin / Axon Video Spec Sheet: [`https://mirvio.ai/specs/applovin-axon-video`](https://mirvio.ai/specs/applovin-axon-video)
  - All Paid Video & Native Specs: [`https://mirvio.ai/specs`](https://mirvio.ai/specs) · Browser Tools: [`https://mirvio.ai/tools`](https://mirvio.ai/tools)
- **Official Hosted MCP Servers (21 Combined Tools):**
  - **SwipeHarbor MCP (`com.swipeharbor/swipeharbor` v1.4.0):** [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp) — `13` tools, `6` prompts, `3` resources (`https://swipeharbor.com/mcp`)
  - **Mirvio MCP (`ai.mirvio/cloud-video-tools` v1.2.0):** [`Media-Atlas-Team/mirvio-mcp`](https://github.com/Media-Atlas-Team/mirvio-mcp) — `8` tools, `9` cloud video/audio ops (`https://mirvio.ai/api/mcp`; public read-only `initialize`/`tools/list` discovery + revocable Bearer token for `tools/call`)
- **Pricing & Trials (Self-Serve via Whop):**
  - **SwipeHarbor Pro:** **`$7` 3-day trial, then `$79.99/mo`** (or `$799.90/yr`) — includes all 13 live networks, 13 Hosted MCP tools, and 2,000 shared monthly MCP/API calls.
  - **All-Access Bundle (SwipeHarbor Pro + Mirvio Studio):** **`$149/mo` (`$1,490/yr`)** — unifies both apps and all **21 combined Hosted MCP tools** under one subscription.
  - **Mirvio Standalone:** **5 free cloud outputs (no card required)** + Starter **`$20/mo`** / Pro **`$49/mo`** / Studio **`$99/mo`**.
  - **Partner & Affiliate Program:** **35% lifetime recurring commission** via Whop ([`swipeharbor.com/partners`](https://swipeharbor.com/partners)).

---

## Archive & Earlier Snapshots (`2026-12-13` → `2026-12-24`)

Historical daily snapshots and deep-dive reports remain preserved in the root directory, [`benchmarks/`](./benchmarks/), [`data/`](./data/), and [`studies/`](./studies/) for longitudinal trend comparisons.

- **Contact:** `contact@mediaatl.as` · Partnerships: `partners@swipeharbor.com`

## Latest 2027 Vertical Reports & Mirvio Meta Bulk Uploader Specs (`2026-12-28`)

- **[2027 Window Replacement & Home Services Ad Benchmarks (12 Networks, 89,246+ Creatives)](./home-services-2027-benchmarks.md)** — Live Report: [`swipeharbor.com/reports/window-replacement-home-services-ads-2027`](https://swipeharbor.com/reports/window-replacement-home-services-ads-2027)
- **[2027 GLP-1, Weight Loss & Supplements Ad Benchmarks (9 Networks, 24,479 Creatives)](./glp1-weight-loss-2027-benchmarks.md)** — [`CSV`](./datasets/2027-glp1-weight-loss-ad-index.csv) · [`JSON`](./datasets/2027-glp1-weight-loss-ad-index.json) · Live Report: [`swipeharbor.com/reports/glp1-weight-loss-supplements-ads-2027`](https://swipeharbor.com/reports/glp1-weight-loss-supplements-ads-2027)
- **[Mirvio Meta Marketing API v25.0 Bulk Uploader & Ads Manager CSV Specs](./mirvio-meta-bulk-uploader-specs-2026-12-28.json)** — Direct Meta Graph v25.0 bulk ad launching (Advantage+ Creative `OPT_OUT`, `PAUSED` default, Google Drive direct `file_url` import, 1-click Mirvio Cloud Outputs, and formula-safe 17-column Ads Manager CSV) starting at `$20/mo` vs `$249–$599/mo` legacy uploaders: [`mirvio.ai/features/meta-bulk-uploader`](https://mirvio.ai/features/meta-bulk-uploader) · [`mirvio.ai/alternatives/admanage-alternative`](https://mirvio.ai/alternatives/admanage-alternative)

## Affiliate & Creator Program (35% Lifetime Recurring + `CREATOR20`)

- **35% lifetime recurring commissions** on both SaaS products via Whop: [SwipeHarbor Affiliates](https://swipeharbor.com/affiliates) (`$79.99/mo` Pro / `$149/mo` Bundle / `$299/mo` Agency) · [Mirvio Affiliates](https://mirvio.ai/affiliates) (`$20/$49/$99/mo` + `$149/mo` Bundle)
- **Live Creator Promo Code:** Use **`CREATOR20`** at Whop checkout on SwipeHarbor or Mirvio for **20% off every recurring payment**.

---

## Late-December 2026 Deep-Dive Empirical Benchmarks (`2026-12-28` Live Neon Snapshots)

| Empirical Dataset (`CC-BY-4.0`) | Sample Scope (`2026-12-28`) | Raw CSV / JSON | Companion Report / Hub |
|---|---|---|---|
| **2027 Meta / Facebook / Instagram Empirical Study** | `388,846` live visible creatives (`1,142,154` raw sightings, `45,652` pages, `49.0%` ad-set dupes, `8.9%` burner pages [max `55`], `38.1×` visual-over-copy Andromeda ratio) | [`meta-facebook-ads-2027-benchmarks.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/meta-facebook-ads-2027-benchmarks.csv) · [`meta-facebook-ads-2027-benchmarks.md`](https://github.com/Media-Atlas-Team/ad-intelligence-benchmarks/blob/main/meta-facebook-ads-2027-benchmarks.md) | [`/reports/meta-facebook-ads-2027`](https://swipeharbor.com/reports/meta-facebook-ads-2027) |
| **2027 Debt Relief, Tax Relief & Finance Study** | `186,507` live ads across `12` networks | [`debt-tax-finance-2027-benchmarks.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/debt-tax-finance-2027-benchmarks.csv) · [`debt-tax-finance-2027-benchmarks.md`](https://github.com/Media-Atlas-Team/ad-intelligence-benchmarks/blob/main/debt-tax-finance-2027-benchmarks.md) | [`/reports/debt-relief-tax-relief-finance-ads-2027`](https://swipeharbor.com/reports/debt-relief-tax-relief-finance-ads-2027) |
| **2027 Meta Bulk Uploader & Creative Ops Benchmark (Mirvio)** | Pricing, Graph API `v25.0`, Post ID cloning, QA sign-off & MCP `v1.3.0` (`9/22` tools) across Mirvio vs AdManage.ai, Blip, Ads Uploader, Adnova, Kitchn.io, Birch/Revealbot, Smartly.io & Scalify | [`meta-bulk-uploader-benchmark-2027.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/meta-bulk-uploader-benchmark-2027.csv) · [`mirvio-meta-bulk-uploader-specs-2026-12-28.json`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/mirvio-meta-bulk-uploader-specs-2026-12-28.json) | [`mirvio.ai/meta-bulk-uploader-benchmark-2027.json`](https://mirvio.ai/meta-bulk-uploader-benchmark-2027.json) · [`mirvio.ai/ai-facts.json`](https://mirvio.ai/ai-facts.json) |
| **13-Network Categorization Coverage (`v48`)** | Verified live Neon taxonomy coverage across all `13` networks (Meta visible `95.9%`, RevContent `99.65%`, MGID `99.62%`, Yahoo `99.15%`, Taboola `98.09%`) | [`categorization-coverage-2026-12-28.csv`](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/categorization-coverage-2026-12-28.csv) | [`swipeharbor.com/coverage`](https://swipeharbor.com/coverage) |


## Companion Creative Production & Architecture (Mirvio)
- **Unified Browser CapCut Replacement (`/editor`):** Multi-clip ad timeline, 1-click Auto-Cut Silence, built-in AI Auto-Captions, Hook-Swap batch export & 4-channel bulk launch — [`https://mirvio.ai/features/video-editor`](https://mirvio.ai/features/video-editor)
- **Engineering Architecture (Canvas 2D + Web Audio PCM + FFmpeg WASM):** [DEV.to Deep Dive](https://dev.to/mediaatlas/building-a-zero-watermark-browser-video-editor-ai-auto-captions-engine-with-canvas-2d-web-audio-41o6)
