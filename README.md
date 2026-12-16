# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T21:00:00+11:00`
- **Published (Sydney):** `2026-12-16T20:52:22.790363+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `b7eb021b89a2b158c145317793c8c264bd441375288328a7610b1271b44752d9`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-2100.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 136.16 | **133.43** | 124.2 / 133.5 / 142.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 133.27 | **140.99** | 132.3 / 140.4 / 151.4 | +0.0 MW | +0.0 MW |
| **SA1** | 212.49 | **228.76** | 205.9 / 225.7 / 261.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 156.47 | **157.29** | 143.3 / 157.2 / 171.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 175.56 | **179.25** | 165.6 / 178.2 / 196.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-16 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2041` (`v3`: 825 · `v4`: 1216)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,080,907.54` vs AEMO Baseline `A$902,576.30` (**+178,331.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,065,367.65` vs AEMO Baseline `A$886,906.59` (**+178,461.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,475.64` vs AEMO Baseline `A$28,946.35` (**-4,470.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,085,869.15` (`507.1 MWh`) vs AEMO Baseline `A$900,560.19` (`429.6 MWh`) (**+185,308.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.53 | 11.45 | -30.7% |
| QLD1 | 14.08 | 10.31 | -26.7% |
| SA1 | 49.58 | 41.82 | -15.6% |
| TAS1 | 14.77 | 12.09 | -18.1% |
| VIC1 | 16.73 | 13.16 | -21.3% |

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
