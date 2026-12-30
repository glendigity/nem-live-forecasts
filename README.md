# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T00:15:00+11:00`
- **Published (Sydney):** `2026-12-31T00:08:05.739945+11:00` (**`+115s`** before interval start)
- **SHA-256 Digest:** `e25851324fca79e57f1bb2c1905f767ff9b3516c62422c12b5cf521597747cf2`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **121.71** | 110.3 / 121.5 / 134.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 116.11 | **118.07** | 108.1 / 117.5 / 129.9 | +0.0 MW | +0.0 MW |
| **SA1** | 136.77 | **132.87** | 109.9 / 132.1 / 158.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 127.18 | **116.71** | 95.9 / 117.3 / 136.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 135.97 | **125.64** | 107.4 / 125.5 / 144.8 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5930` (`v3`: 825 · `v4`: 1516 · `v5`: 3589)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,375,125.53` vs AEMO Baseline `A$1,964,891.34` (**+410,234.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,330,871.16` vs AEMO Baseline `A$1,923,586.91` (**+407,284.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,484.85` vs AEMO Baseline `A$68,226.18` (**-8,741.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,400,350.67` (`565.0 MWh`) vs AEMO Baseline `A$2,009,452.26` (`621.4 MWh`) (**+390,898.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.31 | -23.1% |
| QLD1 | 11.06 | 8.21 | -25.7% |
| SA1 | 26.98 | 21.82 | -19.1% |
| TAS1 | 19.92 | 13.67 | -31.4% |
| VIC1 | 23.30 | 16.74 | -28.2% |

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.

## 30-Day Shadow-Mode Pilots

Interested in benchmarking **NEM PricePredict** against your incumbent autobidder on your own BESS or VPP asset specs? Email **glen.maisey@gmail.com**.
