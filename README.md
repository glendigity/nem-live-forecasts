# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T06:55:00+11:00`
- **Published (Sydney):** `2026-12-25T06:47:41.380039+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `5e067d0f14f22140c26fe2b79a9d161822466d08421642af095372722c62a3ec`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0655.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 25.00 | **34.47** | 15.5 / 33.3 / 57.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 23.15 | **28.62** | 14.7 / 27.7 / 45.2 | +0.0 MW | -100.0 MW |
| **SA1** | 14.90 | **9.54** | -3.2 / 10.4 / 19.4 | +100.0 MW | +100.0 MW |
| **TAS1** | 11.95 | **4.66** | -5.1 / 5.5 / 11.4 | +100.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **7.92** | 1.2 / 8.2 / 13.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4381` (`v3`: 825 · `v4`: 1516 · `v5`: 2040)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,890,343.10` vs AEMO Baseline `A$1,583,159.54` (**+307,183.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,857,980.03` vs AEMO Baseline `A$1,551,718.85` (**+306,261.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,644.92` vs AEMO Baseline `A$52,769.56` (**-6,124.65**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,893,779.66` (`303.5 MWh`) vs AEMO Baseline `A$1,592,923.67` (`255.6 MWh`) (**+300,855.98**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.18 | 9.75 | -26.1% |
| QLD1 | 11.38 | 8.46 | -25.7% |
| SA1 | 31.41 | 26.01 | -17.2% |
| TAS1 | 19.14 | 13.63 | -28.8% |
| VIC1 | 24.68 | 17.76 | -28.0% |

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
