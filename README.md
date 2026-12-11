# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T21:05:00+11:00`
- **Published (Sydney):** `2026-12-11T20:57:11.549472+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `48e01ef129b0fd3afd034f1c71bebffc8ad0810202b530845801143caab1bd70`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2105.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 230.03 | **222.75** | 201.0 / 223.1 / 243.1 | +0.0 MW | +100.0 MW |
| **QLD1** | 223.72 | **236.19** | 216.1 / 235.5 / 257.4 | +100.0 MW | +0.0 MW |
| **SA1** | 170.44 | **175.05** | 162.3 / 174.3 / 189.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 128.89 | **129.35** | 121.8 / 129.5 / 136.2 | +100.0 MW | +100.0 MW |
| **VIC1** | 139.95 | **139.71** | 128.9 / 139.8 / 149.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `965` (`v3`: 825 · `v4`: 140)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$355,530.10` vs AEMO Baseline `A$267,584.62` (**+87,945.48**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$347,496.46` vs AEMO Baseline `A$260,047.31` (**+87,449.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$8,821.43` vs AEMO Baseline `A$9,628.10` (**-806.67**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$357,998.41` (`517.9 MWh`) vs AEMO Baseline `A$293,743.19` (`612.1 MWh`) (**+64,255.22**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.63 | 11.36 | -10.1% |
| QLD1 | 13.47 | 10.69 | -20.6% |
| SA1 | 25.48 | 17.19 | -32.6% |
| TAS1 | 13.08 | 10.26 | -21.6% |
| VIC1 | 17.19 | 12.82 | -25.4% |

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
