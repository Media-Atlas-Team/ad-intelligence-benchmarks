# Direct-Response Ad Intelligence Benchmarks (Media Atlas)

Aggregated, PII-free empirical benchmarks across **9 live native & video advertising networks** measured from SwipeHarbor's production crawler index (**727,724** total indexed creatives; **168,231** new in trailing 7d; **658,100** new in trailing 30d as of `2026-12-14T04:30:47.586Z`).

> **Canonical Sources & Free Tools (Media Atlas):**
> [Live Benchmarks](https://swipeharbor.com/benchmarks) · [Trending Creatives](https://swipeharbor.com/trending) · [Free Funnel Audit](https://swipeharbor.com/tools/funnel-audit) · [Brand Ad Lookup](https://swipeharbor.com/brand-ad-lookup) · [SwipeHarbor vs. TrendTrack](https://swipeharbor.com/compare/trendtrack-alternative)  
> [Mirvio Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) · [Paid Video Specs Guide](https://mirvio.ai/specs) · [Mirvio 54+ Tools](https://mirvio.ai/tools)  
> **MCP Registry:** `com.swipeharbor/swipeharbor@1.3.0` (`Media-Atlas-Team/swipeharbor-mcp`) · `ai.mirvio/cloud-video-tools@1.1.1` (`Media-Atlas-Team/mirvio-mcp`)

---

## 1. Multi-Network Ad Catalog & Multi-Period Velocity (Snapshot `2026-12-14`)

| Network | Total Indexed Ads | New Ads (7d) | New Ads (30d) | Video Creatives | Image Creatives | Video Share |
|---|---:|---:|---:|---:|---:|---:|
| `taboola` | 228,904 | 45,735 | 228,976 | 131 | 228,773 | 0.1% |
| `mgid` | 184,202 | 46,655 | 184,201 | 0 | 184,202 | 0.0% |
| `youtube` | 110,793 | 28,737 | 65,239 | 71,811 | 0 | 64.8% |
| `outbrain` | 74,975 | 27,489 | 74,975 | 0 | 74,975 | 0.0% |
| `revcontent` | 52,904 | 12,583 | 52,904 | 0 | 52,904 | 0.0% |
| `dianomi` | 35,733 | 4,528 | 35,733 | 0 | 35,733 | 0.0% |
| `newsbreak` | 27,832 | 1,974 | 6,519 | 13,731 | 14,087 | 49.3% |
| `smartnews` | 8,207 | 465 | 8,207 | 0 | 8,207 | 0.0% |
| `rumble` | 4,174 | 65 | 1,346 | 3,530 | 644 | 84.6% |
| **Total (`9` networks)** | **727,724** | **168,231** | **658,100** | **89,203** | **599,525** | **12.3%** |

*(YouTube catalog indexes playable video creative URLs without separate static thumbnail image counts; see `benchmarks-2026-12-14.json` and `network-catalog-benchmarks-2026-12-14.csv`.)*

---

## 2. Spoken VSL Transcript Corpus (`Rumble Direct-Response VSLs`)

- **Indexed Spoken VSL Transcripts:** `12,212`
- **Median VSL Duration (p50):** `78s` · **p75:** `151s` · **Mean:** `87s`

---

## 3. NewsBreak Native Category Distribution (7d / 30d / Catalog Total)

| Rank | Primary Category | New Ads (7d) | New Ads (30d) | Catalog Total |
|---:|---|---:|---:|---:|
| 1 | `unknown` | 938 | 2,990 | 10,433 |
| 2 | `health` | 544 | 1,597 | 6,863 |
| 3 | `other` | 214 | 556 | 3,130 |
| 4 | `ecommerce` | 123 | 600 | 2,619 |
| 5 | `wealth` | 83 | 207 | 1,287 |
| 6 | `apps` | 89 | 267 | 1,055 |
| 7 | `make_money_online` | 19 | 61 | 777 |
| 8 | `relationships` | 65 | 152 | 639 |
| 9 | `insurance` | 28 | 106 | 545 |
| 10 | `benefits` | 2 | 28 | 326 |
| 11 | `survival` | 19 | 28 | 63 |
| 12 | `mass_tort` | 3 | 4 | 35 |

---

## Methodology & Privacy Scope

- **Zero PII / Zero Proprietary Source:** Strictly aggregated network, format, duration, and category counters. Individual customer, advertiser contact, and proprietary capture code remain private.
- **License (`CC-BY-4.0`):** Free to quote, cite, or graph with attribution:

```text
Source: SwipeHarbor Live Ad Intelligence Index by Media Atlas (https://swipeharbor.com/benchmarks, verified 2026-12-14T04:30:47.586Z).
```
