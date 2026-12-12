# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T09:40:00+11:00`
- **Published (Sydney):** `2026-12-13T09:32:12.655967+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `da46fd5e6dc50bf8294271427d66a2e41760d9cd441fc09188ee179ff77b3697`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0940.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **78.64** | 67.2 / 79.2 / 88.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.51 | **68.76** | 60.8 / 68.6 / 77.5 | +0.0 MW | +0.0 MW |
| **SA1** | 70.17 | **71.30** | 52.4 / 70.8 / 92.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 82.95 | **81.91** | 74.3 / 82.3 / 88.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 78.84 | **76.33** | 64.3 / 76.9 / 86.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1391` (`v3`: 825 · `v4`: 566)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,252.32` vs AEMO Baseline `A$469,289.64` (**+110,962.68**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,455.23` vs AEMO Baseline `A$458,999.38` (**+110,455.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$15,240.64` vs AEMO Baseline `A$16,714.61` (**-1,473.97**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$549,801.99` (`69.1 MWh`) vs AEMO Baseline `A$438,256.93` (`34.0 MWh`) (**+111,545.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.97 | 11.48 | -17.8% |
| QLD1 | 14.69 | 11.03 | -24.9% |
| SA1 | 27.58 | 19.92 | -27.8% |
| TAS1 | 14.17 | 12.17 | -14.1% |
| VIC1 | 17.96 | 14.19 | -21.0% |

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
