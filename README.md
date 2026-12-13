# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T18:05:00+11:00`
- **Published (Sydney):** `2026-12-13T17:57:12.004875+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e43e40d073608d6a46b48ed5e262264d2d8b02bc551f472d9e2896bb9c05aef7`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 210.00 | **186.56** | 152.3 / 188.5 / 216.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 168.76 | **164.75** | 141.2 / 165.0 / 187.8 | +0.0 MW | +0.0 MW |
| **SA1** | 101.05 | **141.65** | 95.9 / 137.3 / 200.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 74.12 | **106.52** | 77.1 / 104.3 / 142.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 47.06 | **102.36** | 64.1 / 102.1 / 138.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1487` (`v3`: 825 · `v4`: 662)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$533,969.18` vs AEMO Baseline `A$423,076.71` (**+110,892.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$522,206.99` vs AEMO Baseline `A$411,878.83` (**+110,328.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$16,923.68` vs AEMO Baseline `A$18,605.34` (**-1,681.66**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$575,190.04` (`804.2 MWh`) vs AEMO Baseline `A$449,631.99` (`671.6 MWh`) (**+125,558.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.72 | 11.32 | -17.5% |
| QLD1 | 14.59 | 10.99 | -24.7% |
| SA1 | 28.75 | 20.09 | -30.1% |
| TAS1 | 14.10 | 12.18 | -13.6% |
| VIC1 | 17.64 | 14.01 | -20.6% |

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
