# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T13:20:00+11:00`
- **Published (Sydney):** `2026-12-25T13:12:09.963914+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `0ef1024faf7446a7db7dcadbde6e7c4f9855041121b03b7043b4a7af769363ae`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1320.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.65 | **50.63** | 38.7 / 50.6 / 63.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.21 | **-10.91** | -15.2 / -10.5 / -7.9 | +0.0 MW | +0.0 MW |
| **SA1** | -30.01 | **-30.93** | -39.7 / -30.2 / -24.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.17 | **-53.58** | -93.8 / -51.1 / -17.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -138.00 | **-61.30** | -102.0 / -57.0 / -35.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4455` (`v3`: 825 · `v4`: 1516 · `v5`: 2114)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,905,196.77` vs AEMO Baseline `A$1,594,373.32` (**+310,823.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,872,418.01` vs AEMO Baseline `A$1,562,572.83` (**+309,845.19**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,136.87` vs AEMO Baseline `A$53,262.56` (**-6,125.69**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,921,176.00` (`569.7 MWh`) vs AEMO Baseline `A$1,615,885.28` (`470.3 MWh`) (**+305,290.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.79 | -25.5% |
| QLD1 | 11.25 | 8.38 | -25.5% |
| SA1 | 31.00 | 25.71 | -17.1% |
| TAS1 | 19.42 | 13.71 | -29.4% |
| VIC1 | 24.80 | 17.77 | -28.3% |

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
