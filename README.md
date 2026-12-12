# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T02:15:00+11:00`
- **Published (Sydney):** `2026-12-13T02:07:09.927853+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `b966fa5a077ef9e35e02a29819c50f7f50832a60ba168bb5374fc1fbf259e1ab`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 254.73 | **192.94** | 161.9 / 194.1 / 221.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 206.01 | **169.64** | 143.4 / 170.0 / 195.2 | +0.0 MW | +0.0 MW |
| **SA1** | 229.00 | **212.00** | 182.1 / 210.9 / 245.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 207.06 | **175.22** | 142.7 / 177.5 / 201.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 235.75 | **196.99** | 171.0 / 197.4 / 222.1 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1302` (`v3`: 825 · `v4`: 477)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$565,933.97` vs AEMO Baseline `A$460,178.51` (**+105,755.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$555,491.27` vs AEMO Baseline `A$450,297.94` (**+105,193.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$13,007.98` vs AEMO Baseline `A$14,459.76` (**-1,451.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$508,175.67` (`169.3 MWh`) vs AEMO Baseline `A$399,598.93` (`144.0 MWh`) (**+108,576.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.71 | 11.52 | -16.0% |
| QLD1 | 14.71 | 11.03 | -25.0% |
| SA1 | 28.66 | 20.54 | -28.3% |
| TAS1 | 14.41 | 12.47 | -13.5% |
| VIC1 | 18.36 | 14.52 | -20.9% |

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
