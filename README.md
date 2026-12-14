# Direct-Response Ad Intelligence Benchmarks (Media Atlas)

Aggregated, PII-free empirical benchmarks across **9 live native & video advertising networks** measured from SwipeHarbor's live production crawler index (`724,716` total indexed creatives; `165,224` newly captured in the trailing 7 days as of `2026-12-14T00:18:43.696Z`).

> **Canonical Source:** [SwipeHarbor by Media Atlas](https://swipeharbor.com) · [Brand Ad Lookup (Zero Login)](https://swipeharbor.com/brand-ad-lookup) · [Mirvio Video Ad Tools](https://mirvio.ai/tools)  
> **MCP Registry:** `com.swipeharbor/swipeharbor@1.3.0` (`Media-Atlas-Team/swipeharbor-mcp`) · `ai.mirvio/cloud-video-tools@1.1.1` (`Media-Atlas-Team/mirvio-mcp`)

---

## 1. Multi-Network Ad Catalog & 7-Day Capture Velocity

| Network | Total Indexed Ads | New Ads (7d) | Video Creatives | Image Creatives | Video Share |
|---|---:|---:|---:|---:|---:|
| `taboola` | 228,153 | 44,984 | 130 | 228,023 | 0.1% |
| `mgid` | 183,358 | 45,812 | 0 | 183,358 | 0.0% |
| `youtube` | 110,257 | 28,201 | 71,298 | 0 | 64.7% |
| `outbrain` | 74,352 | 26,866 | 0 | 74,352 | 0.0% |
| `revcontent` | 52,738 | 12,417 | 0 | 52,738 | 0.0% |
| `dianomi` | 35,709 | 4,504 | 0 | 35,709 | 0.0% |
| `newsbreak` | 27,810 | 1,952 | 13,714 | 14,082 | 49.3% |
| `smartnews` | 8,165 | 423 | 0 | 8,165 | 0.0% |
| `rumble` | 4,174 | 65 | 3,530 | 644 | 84.6% |
| **Total (`9` networks)** | **724,716** | **165,224** | **88,672** | **597,071** | **12.2%** |

*(Note: YouTube catalog stores playable video creative references without separate static thumbnail image rows in `image_count`.)*

---

## 2. Spoken VSL Transcript Corpus (`Rumble Direct-Response VSLs`)

- **Indexed Spoken VSL Transcripts:** `12,212`
- **Median VSL Duration (p50):** `78s`
- **Upper Quartile VSL Duration (p75):** `151s`
- **Mean VSL Duration:** `87s`

---

## 3. NewsBreak Native Category Velocity (Trailing 7 Days)

| Rank | Primary Category | New / Active Ads (7d) | Distinct Advertisers (7d) | Avg. Sightings / Ad |
|---:|---|---:|---:|---:|
| 1 | `health` | 715 | 223 | 139.7 |
| 2 | `ecommerce` | 171 | 111 | 59.4 |
| 3 | `wealth` | 124 | 60 | 94.7 |
| 4 | `apps` | 105 | 72 | 612.9 |
| 5 | `relationships` | 75 | 55 | 28.8 |
| 6 | `insurance` | 36 | 19 | 58.4 |
| 7 | `make_money_online` | 26 | 11 | 87.5 |
| 8 | `survival` | 17 | 8 | 21.2 |
| 9 | `lead_generation` | 16 | 2 | 29.4 |
| 10 | `benefits` | 4 | 4 | 3298.5 |

---

## Methodology & Privacy Scope

- **Zero PII / Zero Proprietary Source:** This repository publishes **only** aggregated macro network, format, duration, and category counters. Individual advertiser contact data, customer records, and proprietary collection infrastructure remain strictly private.
- **License (`CC-BY-4.0`):** Free to quote, cite, or graph in research reports, blog posts, and benchmarks with attribution:

```text
Source: SwipeHarbor Live Ad Intelligence Index by Media Atlas (https://swipeharbor.com, verified 2026-12-14).
```
