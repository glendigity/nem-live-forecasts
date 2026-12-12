# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T07:20:00+11:00`
- **Published (Sydney):** `2026-12-13T07:12:13.763449+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `7b6949d213ea0a08b24a3a2e44a8722df161a2abfd4e35624f0b5ab2248f533d`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 73.14 | **69.97** | 61.1 / 70.4 / 77.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.33 | **70.26** | 62.2 / 70.3 / 78.3 | +0.0 MW | +0.0 MW |
| **SA1** | 70.49 | **69.79** | 57.7 / 70.2 / 80.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 74.45 | **71.61** | 63.2 / 71.6 / 80.0 | +0.0 MW | -100.0 MW |
| **VIC1** | 72.14 | **69.92** | 59.4 / 70.5 / 78.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 07:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1361` (`v3`: 825 · `v4`: 536)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$580,592.67` vs AEMO Baseline `A$465,200.92` (**+115,391.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$569,881.00` vs AEMO Baseline `A$455,006.49` (**+114,874.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$14,854.35` vs AEMO Baseline `A$16,324.98` (**-1,470.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$550,100.94` (`61.5 MWh`) vs AEMO Baseline `A$440,061.45` (`104.5 MWh`) (**+110,039.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.15 | 11.64 | -17.8% |
| QLD1 | 14.89 | 11.16 | -25.0% |
| SA1 | 27.92 | 20.12 | -27.9% |
| TAS1 | 14.33 | 12.28 | -14.3% |
| VIC1 | 18.18 | 14.33 | -21.2% |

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
