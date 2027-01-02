# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T15:05:00+11:00`
- **Published (Sydney):** `2027-01-02T14:57:59.657679+11:00` (**`+121s`** before interval start)
- **SHA-256 Digest:** `94146f8600652dcb2c1d420da5b8fc8ca9b6cd46d5c9035acd31ffacc98ecbdd`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1505.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -9.31 | **-7.15** | -11.6 / -7.5 / -1.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -8.71 | **-7.45** | -11.8 / -7.8 / -2.0 | +0.0 MW | +0.0 MW |
| **SA1** | -347.05 | **-261.96** | -389.3 / -264.8 / -120.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-43.15** | -68.3 / -43.0 / -16.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -55.58 | **-49.86** | -69.0 / -50.7 / -27.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6609` (`v3`: 825 · `v4`: 1516 · `v5`: 4268)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,620,506.17` vs AEMO Baseline `A$2,145,434.01` (**+475,072.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,571,253.41` vs AEMO Baseline `A$2,099,838.47` (**+471,414.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,237.79` vs AEMO Baseline `A$74,678.17` (**-9,440.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,636,491.20` (`643.2 MWh`) vs AEMO Baseline `A$2,174,516.64` (`607.0 MWh`) (**+461,974.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.53 | 8.92 | -22.6% |
| QLD1 | 10.52 | 7.84 | -25.4% |
| SA1 | 26.02 | 21.10 | -18.9% |
| TAS1 | 18.96 | 13.25 | -30.2% |
| VIC1 | 21.96 | 15.63 | -28.8% |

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
