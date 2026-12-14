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
  - pricing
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

Aggregated asking-price, inventory-density, and verified price-drop benchmarks computed directly from **2,004,465 live U.S. dealer listings across 22,023 dealerships** in 51 U.S. states and D.C. (part of AutosXchange's **2,071,953 global active vehicles across 23,996 dealerships** including UK `/uk` and France `/fr`).

- **Snapshot Date:** 2026-12-14 (Feed built UTC: `2026-12-13T21:49:41.570Z`)
- **Live Machine Verification:** https://autos-xchange.com/api/verify-stats
- **Transparency & Auditable VIN Sample:** https://autos-xchange.com/transparency
- **Interactive Intel Hub:** https://autos-xchange.com/market
- **MCP Server (AI Assistants):** `https://autos-xchange.com/api/mcp`
- **GitHub Mirror:** https://github.com/xbt916-svg/autosxchange-market-data
- **Kaggle Mirror:** https://www.kaggle.com/datasets/autosxchange/autosxchange-open-us-automotive-market-dataset
- **Hugging Face Mirror:** https://huggingface.co/datasets/Autosxchange/autosxchange-us-auto-market-prices
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Attribution: `Source: AutosXchange Intel Hub (autos-xchange.com/market)`

## Headline Snapshot (2026-12-14)

- **Global Active Vehicles (US + UK + FR):** **2,071,953** across **23,996** dealerships
- **Active U.S. Vehicles Analyzed:** **2,004,465** across **22,023** U.S. dealerships
- **Active UK Vehicles (`/uk`):** **42,534** across **1,490** UK dealerships
- **Active France Vehicles (`/fr`):** **24,954** across **483** France dealerships
- **Active U.S. Verified Price Drops:** **796,993 (39.8%)**
- **U.S. National Median Asking Price:** **$35,456**

## Top 8 U.S. States by Active Inventory

| State | Active Vehicles | Active Dealerships | Price-Drop Share | Median Asking Price |
|---|---:|---:|---:|---:|
| TX | 193,069 | 1,774 | 40.2% | $38,216 |
| FL | 143,335 | 1,412 | 36.4% | $36,798 |
| CA | 136,934 | 1,372 | 36.5% | $37,995 |
| PA | 93,577 | 1,113 | 40.6% | $35,140 |
| NY | 93,423 | 923 | 35.1% | $37,405 |
| OH | 92,864 | 1,034 | 43.1% | $31,585 |
| MI | 92,777 | 836 | 36.9% | $37,133 |
| IL | 72,040 | 766 | 38.2% | $31,879 |

## Files in This Repository

- `data/summary.json` — National headline totals and build timestamps
- `data/us-states-asking-prices.csv` — All 51 states + D.C. asking prices, dealer counts, and price-drop shares
- `data/us-top100-cities-asking-prices.csv` — Top 100 U.S. cities by active dealer inventory
- `data/us-top40-makes-asking-prices.csv` — Top 40 automotive makes with median asking prices and price-drop rates

*Note: All figures reflect dealer-advertised asking prices (not final transaction prices) and contain strictly aggregated market statistics — no individual consumer PII or scraped dealer feeds.*
