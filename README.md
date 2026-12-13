# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T03:15:00+11:00`
- **Published (Sydney):** `2026-12-14T03:07:11.179996+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `b3027dbaaae0bb21e8b8006cbd1fbe24c3accae9a6f13cabbaf4d68972b37cae`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 156.25 | **151.17** | 139.7 / 151.3 / 162.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 126.36 | **129.23** | 120.7 / 129.2 / 137.9 | +100.0 MW | +0.0 MW |
| **SA1** | 132.91 | **137.47** | 125.7 / 136.9 / 151.1 | +100.0 MW | +0.0 MW |
| **TAS1** | 117.16 | **116.37** | 105.6 / 116.7 / 126.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 130.50 | **128.30** | 117.8 / 128.6 / 137.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1599` (`v3`: 825 · `v4`: 774)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$618,650.86` vs AEMO Baseline `A$491,717.82` (**+126,933.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$606,146.37` vs AEMO Baseline `A$479,538.41` (**+126,607.97**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,577.59` vs AEMO Baseline `A$19,359.85` (**-1,782.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$586,328.86` (`202.7 MWh`) vs AEMO Baseline `A$457,119.31` (`165.2 MWh`) (**+129,209.54**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.06 | 11.24 | -20.1% |
| QLD1 | 14.48 | 10.81 | -25.4% |
| SA1 | 27.97 | 19.51 | -30.3% |
| TAS1 | 14.08 | 12.11 | -14.0% |
| VIC1 | 17.60 | 13.80 | -21.6% |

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
