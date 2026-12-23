# Direct-Response Ad Intelligence & Market Trends Benchmarks (Media Atlas)

Aggregated, PII-free empirical **ad benchmarks, creative format splits, domain concentration, and funnel architecture studies** across **13 observed ad networks** (`Meta (Facebook & Instagram)`, `Taboola`, `MGID`, `YouTube`, `Outbrain / Teads`, `RevContent`, `Dianomi`, `NewsBreak`, `MSN Native`, `AppLovin / Axon`, `Yahoo Native`, `SmartNews`, and `Rumble`) measured from SwipeHarbor's live production index (`1,150,434` catalog ads across 12 networks in [`benchmarks.json`](https://swipeharbor.com/api/public/benchmarks.json) plus `19,399+` live AppLovin / Axon MAX SDK creatives and `1,682` verified Axon pixel brands at [`/applovin-ads`](https://swipeharbor.com/applovin-ads) as of `2026-12-23`), paired with Mirvio's canonical paid video & native ad specs ([`/ad-specs.json`](https://mirvio.ai/ad-specs.json)).

> **Evidence Boundary:** Every figure in this repository is a count of observed ad creatives, sightings, formats, landing domains, redirect hops, run days, or response-level eCPM hints. Counts do not measure or estimate advertiser spend, reach, cost per lead (CPL), conversions, or return on ad spend (ROAS).

---

## Featured 2027 Benchmark Datasets (`2026-12-23` Live Snapshots)

| Benchmark Study | Snapshot | Observed Scope | Markdown Report | JSON Dataset | Live Web Study & Hub |
|---|---|---|---|---|---|
| **2027 Insurance Ads Benchmark** | `2026-12-23` | `32,490` ads · `11` networks · `877` landing domains · `134,890` sightings (`81.3%` auto · `86.0%` static · `66.4%` state headlines) | [`benchmarks/2027-insurance-ads-benchmark.md`](./benchmarks/2027-insurance-ads-benchmark.md) | [`data/2027-insurance-ads-benchmark.json`](./data/2027-insurance-ads-benchmark.json) | [2027 Insurance Report](https://swipeharbor.com/reports/insurance-ads-benchmark-2027) · [Insurance Ads Hub (`72,854` classified)](https://swipeharbor.com/insurance-ads) |
| **2027 AppLovin Axon DTC Ads Benchmark** | `2026-12-23` | `17,418` creatives (Dec 21–23 US) · `6,380` Web DTC (`36.6%`) · `582` domains · `61.8%` rewarded video · `463` observed eCPM hints | [`benchmarks/2027-applovin-axon-dtc-benchmark.md`](./benchmarks/2027-applovin-axon-dtc-benchmark.md) | [`data/2027-applovin-axon-dtc-benchmark.json`](./data/2027-applovin-axon-dtc-benchmark.json) | [2027 AppLovin DTC Report](https://swipeharbor.com/reports/applovin-axon-dtc-ads-2027) · [AppLovin / Axon Radar](https://swipeharbor.com/applovin-ads) |

### Key Takeaways & Quick Citation Blocks (`CC-BY-4.0`)

**2027 Insurance Ads Benchmark ([Report](https://swipeharbor.com/reports/insurance-ads-benchmark-2027) · [Hub](https://swipeharbor.com/insurance-ads)):**
> SwipeHarbor observed 32,490 insurance ads on 11 networks through December 23, 2026: 81.3% were auto insurance, 86.0% were static images and 66.4% of headlines named a US state.
>
> Source: [Insurance Ads Benchmark 2027: 32,490 Ads on 11 Networks](https://swipeharbor.com/reports/insurance-ads-benchmark-2027) (SwipeHarbor Research, Media Atlas, CC-BY-4.0)

| Insurance Line | Observed Ads | Share | Video Ads | Video Share | Networks |
|---|---:|---:|---:|---:|---:|
| Auto insurance | 26,402 | 81.3% | 2,193 | 8.3% | 11 |
| Life & final expense | 2,574 | 7.9% | 965 | 37.5% | 10 |
| Medicare | 2,440 | 7.5% | 808 | 33.1% | 11 |
| Home insurance | 1,074 | 3.3% | 589 | 54.8% | 9 |
| **Total (Benchmark Corpus)** | **32,490** | **100.0%** | **4,555** | **14.0%** | **11** |

*(Top 3 networks hold `81.0%`: MGID `14,863`, Meta `5,891` ad records, Taboola `5,562`. SwipeHarbor's broader insurance category hub at [`https://swipeharbor.com/insurance-ads`](https://swipeharbor.com/insurance-ads) classifies `72,854` observed creatives across 12 sources.)*

**2027 AppLovin Axon DTC Ads Benchmark ([Report](https://swipeharbor.com/reports/applovin-axon-dtc-ads-2027) · [Hub](https://swipeharbor.com/applovin-ads)):**
> SwipeHarbor observed 17,418 AppLovin creatives on December 21–23, 2026; 6,380 (36.6%) were web DTC ads on 582 domains, and 61.8% of those were rewarded video.
>
> Source: [AppLovin Axon DTC Ads 2027: 17,418 Creatives Benchmarked](https://swipeharbor.com/reports/applovin-axon-dtc-ads-2027) (SwipeHarbor Research, Media Atlas, CC-BY-4.0)

| Destination Type | Observed Creatives | Share | Rewarded Video | Interstitial Video | Display | Playable End Card | Sightings |
|---|---:|---:|---:|---:|---:|---:|---:|
| Mobile app install | 9,241 | 53.1% | 5,878 | 2,474 | 792 | 97 | 168,680 |
| Web DTC stores & funnels | 6,380 | 36.6% | 3,943 | 2,100 | 332 | 5 | 54,867 |
| Unresolved destination | 1,797 | 10.3% | 653 | 711 | 432 | 1 | 13,255 |
| **Total (Dec 21–23 US)** | **17,418** | **100.0%** | **10,474** | **5,285** | **1,556** | **103** | **236,802** |

*(Among `463` creatives with a visible response price hint — observed hints, not spend — median eCPM hints were `$2.54` for app installs vs. `$0.44` for web DTC. The top `29` web DTC domains running `50+` creatives hold `55.9%` of web DTC volume, led by `musely.com` (`392`), `temu.com` (`354`), `daffodilnovel.com` (`276`), `hellofresh.com` (`264`), `try.officialpurelia.com` (`159`), and `thuma.co` (`152`).)*

---

## Canonical Sources, Public JSON APIs & Free Tools

- **SwipeHarbor Core Hubs:** [SwipeHarbor Home](https://swipeharbor.com/) · [Insurance Ads Hub](https://swipeharbor.com/insurance-ads) · [AppLovin / Axon Ad Spy](https://swipeharbor.com/applovin-ads) · [YouTube Ads by Brand](https://swipeharbor.com/youtube-ads) · [Live Benchmarks](https://swipeharbor.com/benchmarks) · [Funnel Tech Hubs](https://swipeharbor.com/funnels) · [Free Funnel Audit](https://swipeharbor.com/tools/funnel-audit) · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup) · [Chrome Extension (`v1.8.0`)](https://chromewebstore.google.com/detail/swipeharbor-ad-pixel-funn/amhpaiflbdngkpenmdlbdchgkfkfilka)
- **2027 Benchmark Reports:** [Insurance Ads Benchmark 2027](https://swipeharbor.com/reports/insurance-ads-benchmark-2027) · [AppLovin Axon DTC Ads 2027](https://swipeharbor.com/reports/applovin-axon-dtc-ads-2027) · [Auto Insurance Ads 2027](https://swipeharbor.com/reports/auto-insurance-ads-2027) · [Medicare & Final Expense Ads 2027](https://swipeharbor.com/reports/medicare-final-expense-ads-2027) · [Mass Tort & MVA Ads 2027](https://swipeharbor.com/reports/mass-tort-mva-ads-2027)
- **Public JSON & LLM Endpoints:** [`benchmarks.json`](https://swipeharbor.com/api/public/benchmarks.json) · [`applovin-axon`](https://swipeharbor.com/api/public/applovin-axon) · [`swipeharbor.com/llms.txt`](https://swipeharbor.com/llms.txt) · [`mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json) · [`mirvio.ai/llms.txt`](https://mirvio.ai/llms.txt)
- **Mirvio Creative Specs & Browser Tools:** [Mirvio Home](https://mirvio.ai/) · [12-Network Ad Specs (`/specs`)](https://mirvio.ai/specs) · [Specs JSON (`/ad-specs.json`)](https://mirvio.ai/ad-specs.json) · [Zero-Upload Browser Tools (`/tools`)](https://mirvio.ai/tools) · [Mirvio Downloader v1.7.0 (Chrome Web Store)](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)
- **Official Hosted MCP Servers:**
  - `com.swipeharbor/swipeharbor` (`v1.4.0`) — [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp) (`13` tools, `6` prompts, `3` resources; `https://swipeharbor.com/mcp`)
  - `ai.mirvio/cloud-video-tools` (`v1.2.0`) — [`Media-Atlas-Team/mirvio-mcp`](https://github.com/Media-Atlas-Team/mirvio-mcp) (`8` tools, `9` cloud video/audio ops; `https://mirvio.ai/api/mcp`)

---

## 1. Multi-Network Ad Catalog & 7-Day Velocity (Live Snapshot `2026-12-23T17:22:37Z`)

Read directly from [`https://swipeharbor.com/api/public/benchmarks.json`](https://swipeharbor.com/api/public/benchmarks.json):

| Network | Channel | Total Observed Ads | New Ads (7d) | Video Creatives | Image Creatives | Video Share |
|---|---|---:|---:|---:|---:|---:|
| [`taboola`](https://swipeharbor.com/taboola-ad-spy) | native | 262,470 | 21,995 | 133 | 262,337 | 0.1% |
| [`mgid`](https://swipeharbor.com/mgid-ad-spy) | native | 213,796 | 12,299 | 0 | 213,796 | 0.0% |
| [`youtube`](https://swipeharbor.com/youtube-ad-spy) | video | 207,000 | 71,949 | 167,496 | 0 | 80.9% |
| [`meta`](https://swipeharbor.com/facebook-ad-spy) | social | 196,931 | 179,229 | 92,803 | 104,128 | 47.1% |
| [`outbrain`](https://swipeharbor.com/outbrain-ad-spy) | native | 93,649 | 11,498 | 0 | 93,649 | 0.0% |
| [`revcontent`](https://swipeharbor.com/revcontent-ad-spy) | native | 62,037 | 6,481 | 0 | 62,037 | 0.0% |
| [`dianomi`](https://swipeharbor.com/dianomi-ad-spy) | native | 37,015 | 907 | 0 | 37,015 | 0.0% |
| [`newsbreak`](https://swipeharbor.com/newsbreak-ads) | native | 30,410 | 1,977 | 15,536 | 14,860 | 51.1% |
| [`msn_native`](https://swipeharbor.com/msn-native-ad-spy) | native | 24,723 | 16,146 | 0 | 24,723 | 0.0% |
| [`yahoo_native`](https://swipeharbor.com/yahoo-native-ad-spy) | native | 9,058 | 6,738 | 0 | 9,058 | 0.0% |
| [`smartnews`](https://swipeharbor.com/smartnews-ad-spy) | native | 9,049 | 670 | 0 | 9,049 | 0.0% |
| [`rumble`](https://swipeharbor.com/rumble-ad-spy) | video | 4,296 | 82 | 3,618 | 678 | 84.2% |
| **12-Network Catalog Subtotal** | **all** | **1,150,434** | **329,971** | **279,586** | **831,330** | **24.3%** |
| [`applovin`](https://swipeharbor.com/applovin-ads) *(Layer B MAX SDK)* | mobile in-app | 19,399+ | live | 84.3% *(Dec 21–23 study)* | — | 84.3% |

*(Notes: YouTube's catalog includes `39,504` transparency records awaiting media format classification. Spoken English video ad transcripts cover Rumble video ads (`4,296` Rumble ads / `3,618` video ads). TikTok is not covered by SwipeHarbor. Historical daily snapshots from `2026-12-13` through `2026-12-22` remain preserved in this repository.)*

---

## 2. Historical Studies & Archive Files

- **Dec 2026 AppLovin / Axon & 13-Network Market Trends (`2026-12-22`):** [`studies/dec-2026-applovin-axon-and-13-network-market-trends.md`](./studies/dec-2026-applovin-axon-and-13-network-market-trends.md) · [`applovin-axon-dtc-trends-2026-12-22.csv`](./applovin-axon-dtc-trends-2026-12-22.csv) · [`cross-platform-market-trends-2026-12-22.json`](./cross-platform-market-trends-2026-12-22.json)
- **2027 Auto Insurance, Medicare/Final Expense & Mass Tort/MVA Studies (`2026-12-19`):**
  - [2027 Auto Insurance Study](https://swipeharbor.com/reports/auto-insurance-ads-2027) — [`auto-insurance-network-benchmarks-2026-12-19.csv`](./auto-insurance-network-benchmarks-2026-12-19.csv) · [`auto-insurance-newsbreak-cpm-2026-12-19.csv`](./auto-insurance-newsbreak-cpm-2026-12-19.csv)
  - [2027 Medicare & Final Expense Study](https://swipeharbor.com/reports/medicare-final-expense-ads-2027) — [`medicare-final-expense-benchmarks-2026-12-19.csv`](./medicare-final-expense-benchmarks-2026-12-19.csv)
  - [2027 Mass Tort & MVA Study](https://swipeharbor.com/reports/mass-tort-mva-ads-2027) — [`mass-tort-mva-benchmarks-2026-12-19.csv`](./mass-tort-mva-benchmarks-2026-12-19.csv)
- **Dec 16 12-Network Store & Funnel X-Ray Study (`2026-12-16`):** [`studies/dec-2026-12-network-meta-native-funnel-xray.md`](./studies/dec-2026-12-network-meta-native-funnel-xray.md) · [`benchmarks-2026-12-16.json`](./benchmarks-2026-12-16.json) · [`network-catalog-benchmarks-2026-12-16.csv`](./network-catalog-benchmarks-2026-12-16.csv) · [`newsbreak-category-velocity-7d-2026-12-16.csv`](./newsbreak-category-velocity-7d-2026-12-16.csv)
- **Q4 2026 Native vs. Social DR Baseline (`2026-12-15`):** [`studies/q4-2026-native-vs-social-dr-benchmarks.md`](./studies/q4-2026-native-vs-social-dr-benchmarks.md)

---

## 3. Mirvio 12-Network Paid Video & Native Ad Specs Reference (`schema 2026-12-14.v2`)

Mirrored from [`https://mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json) (see [`mirvio-ad-specs-2026-12-14.json`](./mirvio-ad-specs-2026-12-14.json) and visual guide at [`https://mirvio.ai/specs`](https://mirvio.ai/specs)):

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

---

## Methodology, Privacy Scope & License (`CC-BY-4.0`)

- **Zero PII / Zero Proprietary Source:** Strictly aggregated network, format, domain, headline-reuse, run-day, and ad-spec datasets. Customer records and capture infrastructure remain private.
- **Fail-Closed Reporting:** All figures come directly from SwipeHarbor's live production benchmark snapshots and Mirvio's canonical [`/ad-specs.json`](https://mirvio.ai/ad-specs.json) without estimated spend, synthetic multipliers, or fallback approximations.
- **License (`CC-BY-4.0`):** Free to quote, cite, chart, or ingest into research pipelines with attribution:
  > Source: SwipeHarbor Live Ad Intelligence Benchmarks by Media Atlas (`https://swipeharbor.com/benchmarks`, verified `2026-12-23`) & Mirvio Canonical Paid Video Ad Specs Reference (`https://mirvio.ai/ad-specs.json`, schema `2026-12-14.v2`).
- **Contact:** `contact@mediaatl.as` · Partnerships: `partners@swipeharbor.com`
