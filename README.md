# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T02:30:00+11:00`
- **Published (Sydney):** `2026-12-14T02:22:08.940531+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `391f5f67b9e659941d8ebc50b4b2863e4b67fc7af0aba02e535c020f977355bc`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-0230.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 143.72 | **140.62** | 131.1 / 140.6 / 150.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 114.04 | **118.33** | 110.9 / 118.2 / 126.3 | +0.0 MW | +0.0 MW |
| **SA1** | 122.74 | **128.48** | 117.8 / 127.8 / 141.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.16 | **73.74** | 70.0 / 73.5 / 78.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 122.56 | **121.76** | 113.3 / 122.0 / 129.4 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1587` (`v3`: 825 · `v4`: 762)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$608,111.74` vs AEMO Baseline `A$481,843.11` (**+126,268.63**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$595,697.67` vs AEMO Baseline `A$469,759.94` (**+125,937.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,433.22` vs AEMO Baseline `A$19,196.63` (**-1,763.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$587,250.54` (`300.8 MWh`) vs AEMO Baseline `A$457,238.27` (`252.9 MWh`) (**+130,012.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.12 | 11.29 | -20.0% |
| QLD1 | 14.54 | 10.85 | -25.4% |
| SA1 | 28.09 | 19.60 | -30.2% |
| TAS1 | 14.12 | 12.13 | -14.0% |
| VIC1 | 17.69 | 13.86 | -21.7% |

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
