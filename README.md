# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T15:35:00+11:00`
- **Published (Sydney):** `2026-12-17T15:27:12.497425+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `205a124293b246dc9181217cda65302fe47fbaa0fc4d3f9bcc73c95d9e57a3ef`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.02 | **109.66** | 74.3 / 110.0 / 143.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 55.16 | **102.86** | 64.6 / 103.7 / 138.0 | -100.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-8.95** | -18.5 / -7.8 / -3.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.03 | **5.77** | -23.7 / 4.5 / 42.6 | +0.0 MW | +100.0 MW |
| **VIC1** | -8.26 | **-9.00** | -17.0 / -8.2 / -4.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2258` (`v3`: 825 · `v4`: 1433)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,138,090.29` vs AEMO Baseline `A$933,352.66` (**+204,737.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,121,369.22` vs AEMO Baseline `A$916,325.55` (**+205,043.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,507.72` vs AEMO Baseline `A$33,269.33` (**-4,761.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,133,821.68` (`308.5 MWh`) vs AEMO Baseline `A$933,539.63` (`321.1 MWh`) (**+200,282.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.47 | 11.30 | -31.4% |
| QLD1 | 14.36 | 10.50 | -26.9% |
| SA1 | 46.06 | 38.84 | -15.7% |
| TAS1 | 15.31 | 12.32 | -19.5% |
| VIC1 | 16.20 | 13.03 | -19.6% |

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
