# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T09:30:00+11:00`
- **Published (Sydney):** `2026-12-12T09:22:32.766917+11:00` (**`+148s`** before interval start)
- **SHA-256 Digest:** `9e1e71e435e91962605da294384bc31e10853932428b4252b9f695c812561083`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-0930.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 70.21 | **69.28** | 59.1 / 69.7 / 78.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 64.88 | **66.04** | 56.6 / 65.8 / 76.4 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **-3.25** | -10.0 / -3.4 / 3.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 5.12 | **7.58** | 2.5 / 6.6 / 16.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 4.99 | **7.54** | 0.4 / 7.2 / 15.9 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1111` (`v3`: 825 · `v4`: 286)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$423,612.23` vs AEMO Baseline `A$347,257.83` (**+76,354.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$414,672.39` vs AEMO Baseline `A$338,806.01` (**+75,866.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,965.30` vs AEMO Baseline `A$11,020.78` (**-1,055.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$416,574.55` (`153.7 MWh`) vs AEMO Baseline `A$337,057.75` (`88.4 MWh`) (**+79,516.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.52 | 11.69 | -13.5% |
| QLD1 | 14.50 | 11.20 | -22.8% |
| SA1 | 24.93 | 17.12 | -31.3% |
| TAS1 | 13.40 | 10.60 | -20.9% |
| VIC1 | 17.28 | 13.00 | -24.8% |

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
