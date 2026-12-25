# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T15:00:00+11:00`
- **Published (Sydney):** `2026-12-25T14:53:13.683928+11:00` (**`+107s`** before interval start)
- **SHA-256 Digest:** `eebb98e351754c259911d407ea60f2bd785069117ab1c660f1cf46e14c94e0aa`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1500.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 12.40 | **18.11** | 10.5 / 16.9 / 29.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -8.00 | **-11.61** | -15.6 / -11.3 / -8.6 | +0.0 MW | +0.0 MW |
| **SA1** | -17.52 | **-19.62** | -26.3 / -19.0 / -15.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -69.66 | **-62.35** | -76.0 / -63.0 / -47.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -66.00 | **-70.53** | -83.1 / -69.4 / -62.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4473` (`v3`: 825 · `v4`: 1516 · `v5`: 2132)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,143.61` vs AEMO Baseline `A$1,595,715.57` (**+310,428.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,314.85` vs AEMO Baseline `A$1,563,881.74` (**+309,433.10**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,266.98` vs AEMO Baseline `A$53,393.36` (**-6,126.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,788.73` (`615.8 MWh`) vs AEMO Baseline `A$1,617,297.05` (`501.0 MWh`) (**+304,491.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.81 | -25.4% |
| QLD1 | 11.21 | 8.36 | -25.4% |
| SA1 | 30.92 | 25.65 | -17.0% |
| TAS1 | 19.46 | 13.75 | -29.3% |
| VIC1 | 24.84 | 17.80 | -28.3% |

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
