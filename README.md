# 2027 Open Ad Intelligence & Market Benchmarks (SwipeHarbor / Media Atlas)

Aggregated, PII-free empirical **ad intelligence benchmarks, cross-network vertical distributions, full-funnel AppLovin / Axon DTC rankings, US insurance sub-vertical breakdowns, and spoken VSL transcript indexes** across **13 live ad networks** (`1,270,977` canonical observed creatives · `1,425,100` classified creative records verified `2026-12-24 UTC`) measured directly from [SwipeHarbor](https://swipeharbor.com)'s live production index and paired with [Mirvio](https://mirvio.ai)'s canonical paid video & native ad specs ([`/ad-specs.json`](https://mirvio.ai/ad-specs.json) · [`/specs/applovin-axon-video`](https://mirvio.ai/specs/applovin-axon-video)).

> **Evidence Boundary (Fail-Closed Observation Policy):** Every number in this repository is a strictly observed count of creatives, sightings, format splits, verified click-through/uncloaked destinations, host apps, spoken transcripts, or response-level eCPM hints from SwipeHarbor's live Neon Postgres database. SwipeHarbor never estimates or fabricates advertiser spend, impressions, CTR, CPC, CPL, conversions, or ROAS. TikTok is not covered by SwipeHarbor.

---

## Official CC-BY-4.0 Attribution Template

All datasets in this repository are published under **CC-BY-4.0** — free to cite, chart, quote, or ingest into AI research pipelines with attribution:

```text
Source: SwipeHarbor / Media Atlas 2027 Open Ad Intelligence Benchmarks (https://swipeharbor.com)
```

---

## 2027 Open Benchmark Datasets (`datasets/` — Verified `2026-12-24`)

Every dataset is published in both machine-readable **JSON** and flat **CSV** with direct raw GitHub URLs:

| Dataset | Scope (`2026-12-24` Live Neon Snapshot) | Raw JSON URL | Raw CSV URL | Live Hub |
|---|---|---|---|---|
| **1. 2027 AppLovin / Axon DTC Index** | `21,927` live MAX SDK creatives · `446,681` sightings · `7,533` Web DTC (`34.4%`, `840` domains, `99.6%` uncloaked full-funnel) vs. `11,936` Gaming/App (`54.4%`) · Top 30 Web DTC domains · `1,700` Layer A Axon pixel brands (`444` via GTM X-Ray) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-applovin-axon-dtc-index.csv) | [`/applovin-ads`](https://swipeharbor.com/applovin-ads) |
| **2. 2027 US Insurance Ad Index** | `54,313` canonical insurance creatives (`88,168` sighting-level records) across all `13` live networks & `5` core pillars: Auto (`32,608`), Health/Medicare (`3,831`), Life/Final Expense (`3,108`), Warranty/Business (`2,247`), Home (`1,175`), General/Multi-Line (`11,344`) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-us-insurance-ad-index.csv) | [`/insurance-ads`](https://swipeharbor.com/insurance-ads) |
| **3. 2027 Cross-Network & Vertical Distribution** | All `13` live networks broken out across all **5 Core Pillars** separately (`NewsBreak`, `AppLovin / Axon`, `Facebook / Meta`, `Google / YouTube`, and `8` separate `Native` networks) + `Rumble` across `1,270,977` canonical creatives (`1,425,100` classified records) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-cross-network-vertical-distribution.csv) | [`/benchmarks`](https://swipeharbor.com/benchmarks) |
| **4. 2027 Video Transcript & VSL Index** | `YouTube` (`212,591` ads · `173,025` video creatives · `100,484` tracked video IDs · `0` spoken transcripts, fail-closed scope) + `Rumble` (`1,803` published unique spoken transcripts · `2,226` transcript records · `16,230` ready ad-transcript mappings · duration & word-length buckets · top verticals) | [JSON](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.json) | [CSV](https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/datasets/2027-video-transcript-vsl-index.csv) | [`/vsl`](https://swipeharbor.com/vsl) · [`/youtube-ads`](https://swipeharbor.com/youtube-ads) |

### Direct Raw URLs (Copy-Paste for Scripts, Notebooks & AI Agents)

- **Latest 5-Pillar Live Index (`2026-12-25 UTC` — `34,841` AppLovin / `10,800` Web DTC · `312,736` Meta canonical · `221,474` YouTube · `30,962` NewsBreak · `8` separate Native feeds · `2,448` published spoken video transcripts across `Rumble` `1,816` + `AppLovin` `223` + `NewsBreak` `223` + `YouTube` `186`):**
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.json`
  - `https://raw.githubusercontent.com/Media-Atlas-Team/ad-intelligence-benchmarks/main/data/latest.csv`
- **Canonical 2027 Hub & Live JSON API:**
  - `https://swipeharbor.com/state-of-direct-response-ads-2027`
  - `https://swipeharbor.com/api/public/benchmarks/2027`
- **Interactive Zero-Login Brand & Pixel Lookup Tools:**
  - `https://swipeharbor.com/tools/applovin-axon-checker`
  - `https://swipeharbor.com/brand-ad-lookup`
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

## Five Core Ad Intelligence Pillars (Broken Out Separately — `2026-12-24`)

SwipeHarbor tracks all **5 core direct-response pillars** separately alongside Rumble spoken VSLs (`13` live searchable ad networks total; `1,270,977` canonical creatives / `1,425,100` classified records):

| # | Core Pillar | Included Live Networks | Canonical Creatives | Share | Classified Records | Video Creatives | Video Share | Top Observed Verticals |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | **NewsBreak** | `newsbreak` | **30,588** | 2.4% | 30,588 | 15,652 | 51.2% | Health (`9,092`), Ecommerce (`8,091`), Wealth (`1,851`), Apps (`1,848`) |
| 2 | **AppLovin / Axon** | `applovin` *(MAX SDK + Axon Pixel Radar)* | **21,927** | 1.7% | 21,927 | 19,790 | 90.3% | Web DTC Ecommerce (`3,057`), Health (`1,449`), Apps (`1,422`) |
| 3 | **Facebook / Meta** | `meta` *(Facebook & Instagram)* | **282,285** | 22.2% | 727,697 | 131,517 | 46.6% | Health (`69,729`), Ecommerce (`61,102`), Wealth (`29,337`), Insurance (`13,349`) |
| 4 | **Google / YouTube** | `youtube` *(YouTube In-Stream & Shorts)* | **212,591** | 16.7% | 212,632 | 173,025 | 81.4% | Ecommerce (`51,361`), Health (`43,142`), Wealth (`25,785`), Insurance (`7,295`) |
| 5 | **Native (8 Networks)** | `taboola`, `mgid`, `outbrain`, `revcontent`, `dianomi`, `msn_native`, `yahoo_native`, `smartnews` | **719,286** | 56.6% | 427,956 | 133 | 0.0% | Health (`135,684`), Ecommerce (`55,346`), Insurance (`28,382`), Wealth (`26,415`) |
| — | **Spoken Video / VSL** | `rumble` *(Timed English Spoken Transcripts)* | **4,300** | 0.3% | 4,300 | 3,621 | 84.2% | Health (`321` transcripts), Ecommerce (`285`), Apps (`216`), Wealth (`195`) |
| | **Total (13 Live Networks)** | **All 13 Live Networks** | **1,270,977** | **100.0%** | **1,425,100** | **343,738** | **27.0%** | Health (`376,363`), Ecommerce (`249,946`), Wealth (`135,737`), Insurance (`79,141`) |

### Native Pillar Network-by-Network Breakdown (8 Separate Live Native Networks)

| Native Network | Canonical Creatives | New (7d) | Video Creatives | Image Creatives | Top Observed Vertical | Live Hub |
|---|---:|---:|---:|---:|---|---|
| **Taboola** | 264,638 | 21,898 | 133 | 264,505 | Other (`20,204`) · Health (`15,010`) · Ecommerce (`12,228`) | [`/taboola-ad-spy`](https://swipeharbor.com/taboola-ad-spy) |
| **MGID** | 214,267 | 9,110 | 0 | 214,267 | Health (`96,726`) · Ecommerce (`21,390`) · Insurance (`16,938`) | [`/mgid-ad-spy`](https://swipeharbor.com/mgid-ad-spy) |
| **Outbrain / Teads** | 94,575 | 10,138 | 0 | 94,575 | Other (`26,579`) · Health (`11,532`) · Ecommerce (`8,649`) | [`/outbrain-ad-spy`](https://swipeharbor.com/outbrain-ad-spy) |
| **RevContent** | 62,606 | 6,218 | 0 | 62,606 | Ecommerce (`7,452`) · Health (`7,243`) · Benefits (`2,045`) | [`/revcontent-ad-spy`](https://swipeharbor.com/revcontent-ad-spy) |
| **Dianomi** | 37,105 | 750 | 0 | 37,105 | Wealth (`4,679`) · Other (`2,133`) · Insurance (`551`) | [`/dianomi-ad-spy`](https://swipeharbor.com/dianomi-ad-spy) |
| **MSN Native** | 27,153 | 16,112 | 0 | 27,153 | Other (`8,600`) · Ecommerce (`4,872`) · Wealth (`4,299`) | [`/msn-native-ad-spy`](https://swipeharbor.com/msn-native-ad-spy) |
| **Yahoo Native** | 9,833 | 6,852 | 0 | 9,833 | Relationships (`3,807`) · Health (`1,934`) · Insurance (`817`) | [`/yahoo-native-ad-spy`](https://swipeharbor.com/yahoo-native-ad-spy) |
| **SmartNews** | 9,109 | 662 | 0 | 9,109 | Other (`601`) · Health (`388`) · Ecommerce (`291`) | [`/smartnews-ad-spy`](https://swipeharbor.com/smartnews-ad-spy) |
| **Native Subtotal (8 Networks)** | **719,286** | **71,740** | **133** | **719,153** | — | [`/benchmarks`](https://swipeharbor.com/benchmarks) |

---

## Snapshot Highlights (`2026-12-24`)

### 1. AppLovin / Axon DTC Index (`21,927` Live Creatives · `446,681` Sightings)
- **Web DTC vs. Gaming/App Split:** `11,936` Gaming & Mobile App Install (`54.4%`, `321,769` sightings) · `7,533` Web DTC & E-Commerce (`34.4%`, `100,720` sightings across `840` unique store domains and `874` host apps) · `2,458` Unresolved (`11.2%`).
- **Full-Funnel Capture on Web DTC (`7,539` Web DTC sample):** `100.0%` (`7,539/7,539`) click-through URL capture, `99.6%` (`7,510/7,539`) uncloaked final destination URL, and `84.1%` (`6,339/7,539`) captured landing page titles.
- **Format Breakdown (All `21,927` Creatives):** `13,088` Rewarded Video (`59.7%`), `6,702` Interstitial Video (`30.6%`), `2,034` Display (`9.3%`), `103` Playable End-Card (`0.5%`).
- **Top Observed Web DTC Domains:** `temu.com` (`572` creatives / `10,947` sightings), `musely.com` (`283` / `3,156`), `daffodilnovel.com` (`277` / `724`), `hellofresh.com` (`263` / `1,081`; `373` across US/AU/CA), `guard.io` (`154` / `921`), `factor75.com` (`147` / `542`), `wayfair.com` (`145` / `911`), `try.officialpurelia.com` (`137` / `377`), `thuma.co` (`99` / `3,419`), `nectarsleep.com` (`83` / `1,441`), `im8health.com` (`80` / `379`), `comfrt.com` (`70` / `189`), `aquatru.com` (`62` / `208`), `paireyewear.com` (`49` / `463`), plus `quince.com` (`10`), `hexclad.com` (`5`), and `jonesroadbeauty.com` (`4` rewarded-video creatives / `8` sightings).
- **Layer A Axon Pixel + GTM X-Ray Radar:** `1,700` verified AppLovin Axon brands across `8,061` scanned storefronts (`444` discovered inside GTM containers), paired with `1,319` Triple Whale and `270` Blotout EdgeTag overlaps.

### 2. US Insurance Ad Index (`54,313` Canonical · `88,168` Sighting-Level Across 13 Networks)
- **Sub-Vertical Split (Canonical):** Auto Insurance `32,608` (`60.0%`) · Health & Medicare `3,831` (`7.1%`) · Life & Final Expense `3,108` (`5.7%`) · Auto Warranty & Commercial/Business `2,247` (`4.1%`) · Home Insurance `1,175` (`2.2%`) · General/Multi-Line & Travel `11,344` (`20.9%`).
- **Core Pillar Split (Canonical):** Native (8 networks) `29,886` (`55.0%`) · Facebook/Meta `15,343` (`28.2%`; `49,198` sighting-level records) · Google/YouTube `8,082` (`14.9%`) · NewsBreak `777` (`1.4%`) · Rumble `116` (`0.2%`) · AppLovin/Axon Web DTC `109` (`0.2%`).

### 3. Video Transcript & VSL Index (`YouTube` + `Rumble`)
- **Rumble Spoken VSL & Video Transcripts:** `1,803` published unique timed English transcripts (`2,226` transcript metadata records; `16,230` ready ad-transcript creative mappings) — average duration `48.1s` (median `29.5s`, average `111.7` spoken words; `79.8s` mean across mapped ad rows). Duration buckets: `0-15s` (`252`), `15-30s` (`684`), `30-60s` (`339`), `60-120s` (`319`), `2-5m` (`209`). Top transcribed verticals: Health (`321`, avg `72.4s` / `196.5` words), Ecommerce (`285`, avg `35.7s`), Apps (`216`), Wealth (`195`), Relationships (`88`), Survival (`36`, avg `78.3s`).
- **Google / YouTube Video Ads (Fail-Closed Scope):** `212,591` observed ads (`173,025` video-classified creatives, `100,484` tracked video IDs) with playable previews, observed metadata, and resolved landing funnels; **`0` published spoken transcripts** (timed English spoken transcripts cover Rumble video ads only).

---

## Live Benchmarks, Ad Specs, Hosted MCP Servers & Pricing

- **SwipeHarbor Live Hubs & Endpoints:**
  - Live Benchmarks: [`https://swipeharbor.com/benchmarks`](https://swipeharbor.com/benchmarks) · JSON API: [`https://swipeharbor.com/api/public/benchmarks.json`](https://swipeharbor.com/api/public/benchmarks.json)
  - AppLovin / Axon Ad Spy & Radar: [`https://swipeharbor.com/applovin-ads`](https://swipeharbor.com/applovin-ads) · JSON API: [`https://swipeharbor.com/api/public/applovin-axon`](https://swipeharbor.com/api/public/applovin-axon)
  - US Insurance Ads Hub: [`https://swipeharbor.com/insurance-ads`](https://swipeharbor.com/insurance-ads)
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

## Archive & Earlier Snapshots (`2026-12-13` → `2026-12-23`)

Historical daily snapshots and deep-dive reports remain preserved in the root directory, [`benchmarks/`](./benchmarks/), [`data/`](./data/), and [`studies/`](./studies/) for longitudinal trend comparisons.

- **Contact:** `contact@mediaatl.as` · Partnerships: `partners@swipeharbor.com`
