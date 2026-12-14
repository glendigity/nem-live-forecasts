# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T15:05:00+11:00`
- **Published (Sydney):** `2026-12-14T14:57:13.270546+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `05ff6d0544e1bd9164608dd198f16ee480a4cbd98e9643aeca7db5425c8622d1`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 56.92 | **99.50** | 67.6 / 100.5 / 127.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 48.73 | **87.72** | 55.6 / 89.3 / 114.3 | -100.0 MW | -100.0 MW |
| **SA1** | 228.00 | **178.88** | 82.9 / 184.7 / 263.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 1.27 | **3.04** | -3.6 / 1.2 / 16.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 1.21 | **2.69** | -3.4 / 2.4 / 10.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1729` (`v3`: 825 · `v4`: 904)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$622,832.53` vs AEMO Baseline `A$487,183.07` (**+135,649.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$609,409.00` vs AEMO Baseline `A$473,985.45` (**+135,423.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$20,339.80` vs AEMO Baseline `A$22,201.67` (**-1,861.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$608,247.13` (`513.6 MWh`) vs AEMO Baseline `A$483,074.82` (`402.0 MWh`) (**+125,172.31**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.01 | 11.10 | -20.8% |
| QLD1 | 14.33 | 10.77 | -24.8% |
| SA1 | 27.11 | 19.04 | -29.8% |
| TAS1 | 14.61 | 12.04 | -17.6% |
| VIC1 | 17.07 | 13.37 | -21.6% |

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
