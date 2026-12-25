# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T17:00:00+11:00`
- **Published (Sydney):** `2026-12-25T16:52:14.665441+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `228721171f880b87330aee66afd589b7db8b5b807c6ccb0d71e42cb5af3279ce`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1700.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.65 | **44.44** | 29.1 / 45.1 / 57.9 | +0.0 MW | +0.0 MW |
| **QLD1** | -4.51 | **-5.36** | -8.8 / -5.5 / -1.4 | -100.0 MW | -100.0 MW |
| **SA1** | -9.11 | **-10.93** | -15.7 / -10.6 / -7.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -56.67 | **-43.55** | -66.7 / -45.8 / -14.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -63.60 | **-60.42** | -65.6 / -60.8 / -54.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4495` (`v3`: 825 · `v4`: 1516 · `v5`: 2154)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,906,260.94` vs AEMO Baseline `A$1,596,349.65` (**+309,911.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,873,407.18` vs AEMO Baseline `A$1,564,490.83` (**+308,916.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,464.53` vs AEMO Baseline `A$53,590.96` (**-6,126.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,924,138.45` (`638.9 MWh`) vs AEMO Baseline `A$1,618,134.09` (`524.1 MWh`) (**+306,004.36**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.14 | 9.82 | -25.3% |
| QLD1 | 11.16 | 8.33 | -25.4% |
| SA1 | 30.80 | 25.56 | -17.0% |
| TAS1 | 19.41 | 13.73 | -29.3% |
| VIC1 | 24.83 | 17.77 | -28.4% |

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
