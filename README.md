# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T09:35:00+11:00`
- **Published (Sydney):** `2026-12-29T09:27:11.368982+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `dec61d480afd234596609be428d61b7ffb726d3cc607eb1d6f5e3b1c66432c07`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.11 | **77.07** | 66.2 / 77.3 / 88.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 75.94 | **79.21** | 68.8 / 78.9 / 91.3 | +0.0 MW | +0.0 MW |
| **SA1** | 187.50 | **181.05** | -2.1 / 176.8 / 398.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **25.83** | -1.1 / 20.1 / 70.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **27.80** | -4.2 / 26.8 / 59.5 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 09:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5492` (`v3`: 825 · `v4`: 1516 · `v5`: 3151)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,191,863.90` vs AEMO Baseline `A$1,816,625.48` (**+375,238.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,151,643.53` vs AEMO Baseline `A$1,778,966.76` (**+372,676.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,466.22` vs AEMO Baseline `A$59,743.49` (**-7,277.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,177,359.62` (`336.9 MWh`) vs AEMO Baseline `A$1,813,528.61` (`258.5 MWh`) (**+363,831.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.24 | 9.29 | -24.1% |
| QLD1 | 10.44 | 7.90 | -24.4% |
| SA1 | 27.76 | 22.42 | -19.2% |
| TAS1 | 18.82 | 13.04 | -30.7% |
| VIC1 | 21.99 | 15.85 | -27.9% |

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
