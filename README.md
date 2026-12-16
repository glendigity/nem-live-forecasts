# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T09:15:00+11:00`
- **Published (Sydney):** `2026-12-17T09:07:12.589043+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `a021ed7e410670bd8c84a1eaa7a2414265f0bcc1575d3d1f88fe449bce4a7267`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-0915.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.99 | **100.91** | 78.7 / 101.2 / 122.6 | +0.0 MW | -100.0 MW |
| **QLD1** | 93.83 | **90.55** | 70.3 / 90.4 / 111.4 | +0.0 MW | +0.0 MW |
| **SA1** | 160.01 | **114.14** | 33.5 / 109.1 / 215.8 | +0.0 MW | -100.0 MW |
| **TAS1** | 90.06 | **5.49** | -18.3 / 2.2 / 44.6 | +0.0 MW | +100.0 MW |
| **VIC1** | -34.55 | **-19.91** | -32.8 / -21.3 / -2.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2187` (`v3`: 825 · `v4`: 1362)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,120,368.70` vs AEMO Baseline `A$931,973.94` (**+188,394.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,104,106.92` vs AEMO Baseline `A$915,194.01` (**+188,912.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$27,169.57` vs AEMO Baseline `A$31,951.97` (**-4,782.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,102,709.85` (`342.8 MWh`) vs AEMO Baseline `A$902,145.53` (`262.1 MWh`) (**+200,564.32**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.07 | 11.13 | -30.8% |
| QLD1 | 13.56 | 9.99 | -26.3% |
| SA1 | 47.25 | 39.90 | -15.5% |
| TAS1 | 14.69 | 12.27 | -16.4% |
| VIC1 | 16.57 | 13.30 | -19.7% |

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
