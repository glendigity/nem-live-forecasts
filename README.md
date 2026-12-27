# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T02:25:00+11:00`
- **Published (Sydney):** `2026-12-28T02:17:09.461364+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a97caac496a2aca080b2c121bc0035a1caf07920cb4d418fe78ab8ae8ac5b65c`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **117.47** | 107.9 / 118.2 / 125.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 108.97 | **107.44** | 100.4 / 107.5 / 114.1 | +0.0 MW | +0.0 MW |
| **SA1** | 147.12 | **133.64** | 114.4 / 133.4 / 153.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 125.26 | **109.87** | 95.6 / 110.9 / 120.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 135.58 | **121.34** | 108.1 / 121.8 / 133.4 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5136` (`v3`: 825 · `v4`: 1516 · `v5`: 2795)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,086,243.54` vs AEMO Baseline `A$1,719,445.10` (**+366,798.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,048,568.25` vs AEMO Baseline `A$1,683,723.59` (**+364,844.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,698.88` vs AEMO Baseline `A$57,247.73` (**-6,548.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,088,178.19` (`380.1 MWh`) vs AEMO Baseline `A$1,744,782.24` (`530.6 MWh`) (**+343,395.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.43 | -24.7% |
| QLD1 | 10.62 | 7.97 | -24.9% |
| SA1 | 27.85 | 23.12 | -17.0% |
| TAS1 | 18.97 | 13.18 | -30.5% |
| VIC1 | 22.56 | 16.28 | -27.8% |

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
