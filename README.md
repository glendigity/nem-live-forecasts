# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T08:00:00+11:00`
- **Published (Sydney):** `2026-12-26T07:52:47.641582+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `8412812564f713d80fa057bb0892887b569a0ec7ddcf14701337b1a5b4f737cd`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **23.09** | 18.5 / 22.8 / 28.7 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.94 | **-6.24** | -9.5 / -6.3 / -2.9 | +0.0 MW | +0.0 MW |
| **SA1** | -0.54 | **2.21** | -4.7 / 1.8 / 10.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.12 | **-1.90** | -20.8 / -3.6 / 23.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-12.48** | -18.2 / -12.8 / -5.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4665` (`v3`: 825 · `v4`: 1516 · `v5`: 2324)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,931,084.79` vs AEMO Baseline `A$1,610,082.03` (**+321,002.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,897,356.64` vs AEMO Baseline `A$1,577,464.88` (**+319,891.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,224.48` vs AEMO Baseline `A$54,351.59` (**-6,127.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,945,405.76` (`426.2 MWh`) vs AEMO Baseline `A$1,631,757.34` (`470.7 MWh`) (**+313,648.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.96 | 9.67 | -25.4% |
| QLD1 | 10.99 | 8.19 | -25.4% |
| SA1 | 29.81 | 24.74 | -17.0% |
| TAS1 | 19.26 | 13.56 | -29.6% |
| VIC1 | 24.05 | 17.24 | -28.3% |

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
