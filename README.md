---
license: cc-by-4.0
pretty_name: AutosXchange Open U.S. Automotive Market Dataset
language:
  - en
tags:
  - automotive
  - used-cars
  - car-prices
  - dealership-inventory
  - market-data
  - united-states
  - united-kingdom
  - france
  - motorcycles
  - pricing
  - vin-pricing
  - auto-financing
  - auto-insurance
  - mcp
  - a2a
  - voice-agents
  - ai-agents
task_categories:
  - tabular-regression
size_categories:
  - n<1K
configs:
  - config_name: states
    default: true
    data_files:
      - split: train
        path: data/us-states-asking-prices.csv
  - config_name: cities
    data_files:
      - split: train
        path: data/us-top100-cities-asking-prices.csv
  - config_name: makes
    data_files:
      - split: train
        path: data/us-top40-makes-asking-prices.csv
---

# AutosXchange Open U.S. Automotive Market Dataset (CC BY 4.0)

Aggregated asking-price, inventory-density, and verified price-drop benchmarks computed directly from **2,007,684 live U.S. dealer listings across 22,028 dealerships** in 51 U.S. states and D.C. (part of AutosXchange's **2,074,634 global active vehicles across 24,008 dealerships** including UK `/uk` and France `/fr`).

- **Snapshot Date:** 2026-12-16 (Feed built UTC: `2026-12-16T18:37:55.224Z`)
- **Live Machine Verification:** https://autos-xchange.com/api/verify-stats
- **Transparency & Auditable VIN Sample:** https://autos-xchange.com/transparency
- **Interactive Intel Hub & Dataset:** https://autos-xchange.com/market/data
- **MCP Server (AI Assistants):** `https://autos-xchange.com/api/mcp`
- **A2A Protocol & Agent Card:** https://autos-xchange.com/.well-known/agent-card.json · https://autos-xchange.com/api/a2a
- **Voice-Agent Brief API (ElevenLabs / Vapi / Retell / Siri / Alexa+):** https://autos-xchange.com/api/voice-brief
- **Auto Lenders & Credit Unions:** https://autos-xchange.com/for-lenders
- **Auto Insurance Agencies & Carriers:** https://autos-xchange.com/for-insurance
- **Personal Agent Protocol (Poppy v1.0):** https://autos-xchange.com/.well-known/poppy.json
- **OpenAPI 3.1 & Developer Docs:** https://autos-xchange.com/api/openapi.json · https://autos-xchange.com/developers
- **GitHub Mirror:** https://github.com/xbt916-svg/autosxchange-market-data
- **Kaggle Mirror:** https://www.kaggle.com/datasets/autosxchange/autosxchange-open-us-automotive-market-dataset
- **Hugging Face Mirror:** https://huggingface.co/datasets/Autosxchange/autosxchange-us-auto-market-prices
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Attribution: `Source: AutosXchange Intel Hub (autos-xchange.com/market)`

## Headline Snapshot (2026-12-16)

- **Global Active Vehicles (US + UK + FR):** **2,074,634** across **24,008** dealerships
- **Active U.S. Vehicles Analyzed:** **2,007,684** across **22,028** U.S. dealerships
- **Active UK Vehicles (`/uk`):** **41,973** across **1,496** UK dealerships
- **Active France Vehicles (`/fr`):** **24,977** across **484** France dealerships
- **Active U.S. Verified Price Drops:** **815,432 (40.6%)**
- **U.S. National Median Asking Price:** **$35,448**

## Top 8 U.S. States by Active Inventory

| State | Active Vehicles | Active Dealerships | Price-Drop Share | Median Asking Price |
|---|---:|---:|---:|---:|
| TX | 193,691 | 1,774 | 41.0% | $38,216 |
| FL | 143,098 | 1,412 | 36.8% | $36,793 |
| CA | 137,068 | 1,374 | 37.1% | $37,945 |
| NY | 93,886 | 924 | 35.4% | $37,405 |
| PA | 93,761 | 1,113 | 40.7% | $35,129 |
| MI | 93,251 | 837 | 37.5% | $37,138 |
| OH | 92,813 | 1,033 | 43.9% | $31,514 |
| IL | 72,368 | 766 | 39.3% | $31,912 |

## Files in This Repository

- `data/summary.json` — National headline totals and build timestamps
- `data/us-states-asking-prices.csv` — All 51 states + D.C. asking prices, dealer counts, and price-drop shares
- `data/us-top100-cities-asking-prices.csv` — Top 100 U.S. cities by active dealer inventory
- `data/us-top40-makes-asking-prices.csv` — Top 40 automotive makes with median asking prices and price-drop rates

*Note: All figures reflect dealer-advertised asking prices (not final transaction prices) and contain strictly aggregated market statistics — no individual consumer PII or scraped dealer feeds.*
