# 2027 Open Ad Intelligence & Market Benchmarks (SwipeHarbor / Media Atlas)

Aggregated, PII-free empirical **ad intelligence benchmarks, cross-network vertical distributions, full-funnel AppLovin / Axon DTC rankings, US insurance sub-vertical breakdowns, and multi-network spoken video-ad transcript indexes** across **13 live ad networks** (**`1,143,072`** canonical observed creatives — **`1.75M+`** observed ad records across `1.00M+` live active Meta sightings, `1.78M+` AppLovin sightings, `1.52M+` NewsBreak observations, and `759.1K+` Native catalog executions — and **`3,404`** published spoken video transcripts across **4 networks**, verified `2026-12-27T14:13:03Z`) measured directly from [SwipeHarbor](https://swipeharbor.com)'s live Neon Postgres database and paired with [Mirvio](https://mirvio.ai)'s canonical paid video & native ad specs ([`/ad-specs.json`](https://mirvio.ai/ad-specs.json) · [`/specs/applovin-axon-video`](https://mirvio.ai/specs/applovin-axon-video)).

> **Evidence Boundary (Fail-Closed Observation Policy):** Every number in this repository is a strictly observed count of creatives, sightings, format splits, verified click-through/uncloaked destinations, host apps, Axon pixel detections, spoken transcripts, or response-level eCPM hints from SwipeHarbor's live Neon Postgres database. SwipeHarbor never estimates or fabricates advertiser spend, impressions, CTR, CPC, CPL, conversions, or ROAS. TikTok is not covered by SwipeHarbor.

---

## Official CC-BY-4.0 Attribution Template

All datasets in this repository are published under **CC-BY-4.0** — free to cite, chart, quote, or ingest into AI research pipelines with attribution:

```text
Source: SwipeHarbor / Media Atlas 2027 Open Ad Intelligence Benchmarks (https://swipeharbor.com)
```

---

## 2027 Open Benchmark Datasets (`datasets/` & `data/` — Latest Live Index Verified `2026-12-27`)

Every dataset is published in both machine-readable **JSON** and flat **CSV** with direct raw GitHub URLs:

| Dataset | Scope (`2026-12-27` Live Neon Snapshot / Deep-Dive Snapshots) | Raw JSON URL | Raw CSV URL | Live Hub / Tool |
|---|---|---|---|---|
| **0. Latest 5-Pillar Live Index** | `1,143,072` canonical ads across `13` live networks (`53,814` AppLovin / `19,400` Web DTC · `357,581` Meta canonical / `1,001,350` live active sightings · `233,230` YouTube · `31,456` NewsBreak · `461,512` across `8` separate Native feeds · `3,404` spoken video transcripts across `4` networks) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv) | [`/state-of-direct-response-ads-2027`](https://swipeharbor.com/state-of-direct-response-ads-2027) |
| **1. 2027 AppLovin / Axon DTC Index** | `53,814` live MAX SDK creatives (`2026-12-27`) · `19,400` Web DTC creatives (`36.0%`) across `1,548` domains · `1,722` Axon pixel brands detected across `7,925` scanned domains (`21.7%` adoption) · `647` published Web DTC spoken transcripts · Top 30 Web DTC domains + all 15 Wave 10 brand dossiers (Dec 25 deep-dive file) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.csv) | [`/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker) · [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| **2. 2027 US Insurance Ad Index** | `54,313` canonical insurance creatives (`88,168` sighting-level records, Dec 25 deep-dive) across all `13` live networks & `5` core pillars: Auto (`32,608`), Health/Medicare (`3,831`), Life/Final Expense (`3,108`), Warranty/Business (`2,247`), Home (`1,175`), General/Multi-Line (`11,344`) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.csv) | [`/insurance-ads`](https://swipeharbor.com/insurance-ads) |
| **3. 2027 Cross-Network & Vertical Distribution** | All `13` live networks broken out across all **5 Core Pillars** separately (`NewsBreak`, `AppLovin / Axon`, `Facebook / Meta`, `Google / YouTube`, and `8` separate `Native` feeds) + `Rumble` (`1,143,072` live canonical creatives as of `2026-12-26`; Dec 25 vertical breakdown file) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.csv) | [`/brand-ad-lookup`](https://swipeharbor.com/brand-ad-lookup) · [`/benchmarks`](https://swipeharbor.com/benchmarks) |
| **4. 2027 Multi-Network Video Transcript & VSL Index** | **`3,404` published timed English spoken video transcripts across 4 networks (`2026-12-26`)**: `Rumble` (`1,922`), `NewsBreak` (`649`), `AppLovin Web DTC` (`647`), and `YouTube` (`186` from archived R2 video creatives; `233,230` total YT ads w/ `193,310` playable video ads) + verified opening spoken hooks | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.csv) | [`/vsl`](https://swipeharbor.com/vsl) · [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |

### Direct Raw URLs (Copy-Paste for Scripts, Notebooks & AI Agents)

- **Latest 5-Pillar Live Index (`2026-12-27T14:13:03Z`):**
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv`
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

## Five Core Ad Intelligence Pillars (Broken Out Separately — `2026-12-26`)

SwipeHarbor tracks all **5 core direct-response pillars** separately alongside Rumble spoken VSLs (`13` live searchable ad networks total; **`1,143,072`** canonical creatives and **`3,404`** published spoken video transcripts across `4` networks, verified `2026-12-27T14:13:03Z`):

| # | Core Pillar | Included Live Networks | Canonical Creatives (`2026-12-26`) | Share | Published Spoken Transcripts | Live Hub |
|---:|---|---|---:|---:|---:|---|
| 1 | **NewsBreak** | `newsbreak` *(1,522,010 observations; 68.2% e-commerce video share)* | **31,389** | 2.8% | **649** | [`/newsbreak-ad-spy`](https://swipeharbor.com/newsbreak-ad-spy) |
| 2 | **AppLovin / Axon** | `applovin` *(MAX SDK + Axon Pixel Radar; `17,044` Web DTC across `1,246` domains; `1,663,502` sightings)* | **52,196** | 4.6% | **647** | [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| 3 | **Facebook / Meta** | `meta` *(Facebook & Instagram Canonical; `1,001,350` live active sightings)* | **357,581** | 31.4% | 0 | [`/meta-ad-spy`](https://swipeharbor.com/meta-ad-spy) |
| 4 | **Google / YouTube** | `youtube` *(YouTube In-Stream & Shorts; `193,310` playable video ads)* | **232,105** | 20.4% | **186** | [`/youtube-ad-spy`](https://swipeharbor.com/youtube-ad-spy) |
| 5 | **Native (8 Separate US Feeds)** | `mgid`, `taboola`, `outbrain`, `msn_native`, `revcontent`, `yahoo_native`, `dianomi`, `smartnews` *(`756,537` catalog executions)* | **461,512** | 40.5% | 0 | [`/blog/newsbreak-vs-taboola-outbrain-mgid-2027`](https://swipeharbor.com/blog/newsbreak-vs-taboola-outbrain-mgid-2027) |
| — | **Spoken Video / VSL** | `rumble` *(Timed English Spoken Transcripts; `16,904` ready executions)* | **4,308** | 0.4% | **1,866** | [`/vsl`](https://swipeharbor.com/vsl) |
| | **Total (13 Live Networks)** | **All 13 Live Networks** | **1,143,072** | **100.0%** | **3,348** | [`/state-of-direct-response-ads-2027`](https://swipeharbor.com/state-of-direct-response-ads-2027) |

### Native Pillar Network-by-Network Breakdown (8 Separate Live US Native Feeds — `2026-12-26`)

| Native Network | Canonical Creatives (`2026-12-26`) | Catalog Executions (`2026-12-26`) | Share of Total | Top Observed Verticals (Dec 24 Audit) | Live Hub |
|---|---:|---:|---:|---|---|
| **MGID** | 210,868 | 216,364 | 18.5% | Health · Ecommerce · Insurance | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| **Taboola** | 90,188 | 275,027 | 7.9% | Health · Ecommerce · Lead Gen | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| **Outbrain / Teads** | 69,279 | 99,531 | 6.1% | Health · Ecommerce · Wealth | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| **MSN Native** | 41,963 | 41,897 | 3.7% | Ecommerce · Wealth · Insurance | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| **RevContent** | 27,710 | 64,556 | 2.4% | Ecommerce · Health · Benefits | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| **Yahoo Native** | 11,341 | 12,380 | 1.0% | Relationships · Health · Insurance | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| **Dianomi** | 8,354 | 37,387 | 0.7% | Wealth · Finance · Insurance | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| **SmartNews** | 1,809 | 9,395 | 0.2% | Health · Ecommerce · Lead Gen | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| **Native Subtotal (8 Feeds)** | **461,512** | **756,537** | **40.5%** | — | [`/blog/newsbreak-vs-taboola-outbrain-mgid-2027`](https://swipeharbor.com/blog/newsbreak-vs-taboola-outbrain-mgid-2027) |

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

## Snapshot Highlights (`2026-12-26`)

### 1. AppLovin / Axon DTC Index (`52,196` Live Creatives · `17,044` Web DTC)
- **Live Scale (`2026-12-27T14:13:03Z`):** `52,196` observed MAX SDK creatives (`1,663,502` total sightings across `2,542` host apps; `17,044` Web DTC & e-commerce creatives — `32.7%` across `1,246` domains), **`1,709` verified Axon pixel brands across `7,852` scanned domains (`21.8%` adoption)**, and **`647` published Web DTC spoken video-ad transcripts**.
- **Full-Funnel Capture on Web DTC (Dec 24 Deep-Dive Sample, `7,539` creatives):** `100.0%` click-through URL capture, `99.6%` (`7,510/7,539`) uncloaked final destination URL, and `84.1%` (`6,339/7,539`) captured landing page titles.
- **Zero-Login Checker:** Check any brand domain instantly at [`swipeharbor.com/tools/applovin-axon-checker`](https://swipeharbor.com/tools/applovin-axon-checker).

### 2. US Insurance Ad Index (`54,313` Canonical · `88,168` Sighting-Level Across 13 Networks — Dec 25 Deep-Dive)
- **Sub-Vertical Split (Canonical):** Auto Insurance `32,608` (`60.0%`) · Health & Medicare `3,831` (`7.1%`) · Life & Final Expense `3,108` (`5.7%`) · Auto Warranty & Commercial/Business `2,247` (`4.1%`) · Home Insurance `1,175` (`2.2%`) · General/Multi-Line & Travel `11,344` (`20.9%`).
- **Core Pillar Split (Canonical):** Native (8 networks) `29,886` (`55.0%`) · Facebook/Meta `15,343` (`28.2%`; `49,198` sighting-level records) · Google/YouTube `8,082` (`14.9%`) · NewsBreak `777` (`1.4%`) · Rumble `116` (`0.2%`) · AppLovin/Axon Web DTC `109` (`0.2%`).

### 3. Multi-Network Video Transcript & VSL Index (`3,404` Published Spoken Transcripts Across 4 Networks)
- **Live 4-Network Coverage (`2026-12-27T14:13:03Z`):** Timed English spoken video-ad transcripts with PostgreSQL GIN full-text search are live across **4 networks**:
  - **Rumble:** `1,866` published transcripts (`4,308` canonical ads; `16,904` ready transcript executions)
  - **NewsBreak:** `649` published transcripts (`31,389` canonical ads; `1,522,010` observations) — covering top-observation direct-response video ads including BugMD Vamoose and RelieveX
  - **AppLovin Web DTC:** `647` published transcripts (`52,196` total / `17,044` Web DTC ads) — covering flagship scaling DTC brands including Thuma, Nectar Sleep, Musely, Factor75, Guardio, HelloFresh, Quince, HexClad, Jones Road Beauty, and AirDoctor
  - **Google / YouTube:** `186` published transcripts from archived R2 video creatives (`232,105` total YouTube ads with `193,310` playable video ads)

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
