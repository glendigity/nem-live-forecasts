# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T07:55:00+11:00`
- **Published (Sydney):** `2026-12-21T07:48:04.360525+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `3d4fc165250d2a61c48c2257d55cdc9d24a013f207e90fc1f6e5c36b5eb97544`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0755.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **56.07** | 44.2 / 55.6 / 69.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 40.04 | **39.12** | 26.2 / 39.1 / 52.0 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **3.83** | -6.7 / 2.8 / 17.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 23.49 | **24.86** | 18.5 / 24.3 / 32.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 20.96 | **22.07** | 14.7 / 21.8 / 30.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3283` (`v3`: 825 · `v4`: 1516 · `v5`: 942)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,387,497.37` vs AEMO Baseline `A$1,129,231.10` (**+258,266.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,364,016.36` vs AEMO Baseline `A$1,105,805.21` (**+258,211.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,958.93` vs AEMO Baseline `A$42,727.71` (**-5,768.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,378,903.66` (`71.9 MWh`) vs AEMO Baseline `A$1,134,208.60` (`221.5 MWh`) (**+244,695.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.79 | 10.53 | -28.8% |
| QLD1 | 12.68 | 9.43 | -25.6% |
| SA1 | 34.66 | 29.15 | -15.9% |
| TAS1 | 14.88 | 11.59 | -22.1% |
| VIC1 | 15.87 | 12.21 | -23.1% |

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
