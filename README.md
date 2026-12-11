# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T06:20:00+11:00`
- **Published (Sydney):** `2026-12-12T06:12:18.281271+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `26eb8854583b50aa5c559929e2446b34a14d0795a18d10e1c0cfdeb6ece0f662`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 225.42 | **199.29** | 162.3 / 199.0 / 237.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 230.80 | **217.09** | 177.3 / 216.4 / 257.8 | +0.0 MW | +0.0 MW |
| **SA1** | 228.00 | **210.35** | 157.1 / 212.3 / 256.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 113.57 | **121.58** | 101.2 / 121.5 / 141.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 22.01 | **74.72** | 35.6 / 71.5 / 117.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1077` (`v3`: 825 · `v4`: 252)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$426,197.19` vs AEMO Baseline `A$331,763.56` (**+94,433.62**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$417,555.68` vs AEMO Baseline `A$323,456.86` (**+94,098.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,602.58` vs AEMO Baseline `A$10,630.19` (**-1,027.62**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$357,310.72` (`42.5 MWh`) vs AEMO Baseline `A$283,110.37` (`162.2 MWh`) (**+74,200.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.41 | 11.80 | -12.0% |
| QLD1 | 14.48 | 11.26 | -22.2% |
| SA1 | 24.78 | 16.66 | -32.8% |
| TAS1 | 13.51 | 10.61 | -21.5% |
| VIC1 | 17.40 | 13.08 | -24.8% |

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
