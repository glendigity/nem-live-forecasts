# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T22:45:00+11:00`
- **Published (Sydney):** `2026-12-24T22:37:14.365213+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `97bf556ea632382c6c416cd7aa4943cc76f9e52b25762039372ef50ba131aba3`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-2245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 58.91 | **59.36** | 52.8 / 58.9 / 67.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.56 | **61.63** | 54.6 / 61.1 / 70.2 | +0.0 MW | +0.0 MW |
| **SA1** | 29.23 | **30.44** | 23.8 / 30.2 / 37.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 17.08 | **16.81** | 11.9 / 16.6 / 22.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.00 | **16.15** | 10.8 / 15.8 / 22.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4288` (`v3`: 825 · `v4`: 1516 · `v5`: 1947)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,879,680.60` vs AEMO Baseline `A$1,577,111.84` (**+302,568.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,847,725.87` vs AEMO Baseline `A$1,546,062.82` (**+301,663.05**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,323.88` vs AEMO Baseline `A$52,473.30` (**-6,149.43**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,248.28` (`713.0 MWh`) vs AEMO Baseline `A$1,594,931.42` (`647.0 MWh`) (**+300,316.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.35 | 9.86 | -26.1% |
| QLD1 | 11.51 | 8.55 | -25.8% |
| SA1 | 31.96 | 26.46 | -17.2% |
| TAS1 | 19.34 | 13.74 | -29.0% |
| VIC1 | 25.03 | 17.99 | -28.1% |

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
