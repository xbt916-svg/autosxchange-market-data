# AutosXchange Open U.S. Automotive Market Dataset (CC BY 4.0)

Aggregated asking-price, inventory-density, and verified price-drop benchmarks computed directly from **1,357,439 live dealer listings across 14,619 dealerships** in 51 U.S. states and D.C.

- **Snapshot Date:** 2026-12-14 (Feed built UTC: `2026-12-13T08:31:42.206Z`)
- **Live Machine Verification:** https://autos-xchange.com/api/verify-stats
- **Transparency & Auditable VIN Sample:** https://autos-xchange.com/transparency
- **Interactive Intel Hub:** https://autos-xchange.com/market
- **MCP Server (AI Assistants):** `https://autos-xchange.com/api/mcp`
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — Attribution: `Source: AutosXchange Intel Hub (autos-xchange.com/market)`

## Headline Snapshot (2026-12-14)

- **Active U.S. Vehicles Analyzed:** **1,357,439**
- **Active U.S. Dealerships:** **14,619**
- **Active Verified Price Drops:** **517,631 (38.1%)**
- **National Median Asking Price:** **$35,567**

## Top 8 U.S. States by Active Inventory

| State | Active Vehicles | Active Dealerships | Price-Drop Share | Median Asking Price |
|---|---:|---:|---:|---:|
| TX | 132,660 | 1,191 | 38.6% | $38,193 |
| FL | 99,697 | 953 | 37.0% | $37,150 |
| CA | 90,258 | 890 | 35.4% | $38,607 |
| OH | 67,333 | 693 | 40.6% | $32,115 |
| PA | 63,436 | 743 | 40.0% | $35,312 |
| NY | 62,581 | 613 | 34.3% | $37,880 |
| MI | 56,139 | 544 | 34.7% | $36,792 |
| IL | 49,680 | 520 | 35.3% | $30,913 |

## Files in This Repository

- `data/summary.json` — National headline totals and build timestamps
- `data/us-states-asking-prices.csv` — All 51 states + D.C. asking prices, dealer counts, and price-drop shares
- `data/us-top100-cities-asking-prices.csv` — Top 100 U.S. cities by active dealer inventory
- `data/us-top40-makes-asking-prices.csv` — Top 34 automotive makes with median asking prices and price-drop rates

*Note: All figures reflect dealer-advertised asking prices (not final transaction prices) and contain strictly aggregated market statistics — no individual consumer PII or scraped dealer feeds.*
