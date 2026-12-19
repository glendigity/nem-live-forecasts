# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T08:35:00+11:00`
- **Published (Sydney):** `2026-12-20T08:27:19.998507+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `251b849d355b982d5ba0f0cb1fd520373911a39a5490e778e4273f9db32b5afe`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 12.53 | **33.42** | 18.6 / 32.3 / 51.1 | -100.0 MW | +0.0 MW |
| **QLD1** | 11.73 | **29.83** | 13.3 / 28.7 / 49.6 | -100.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-10.61** | -20.1 / -9.7 / -4.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -0.21 | **-1.48** | -13.5 / -1.4 / 10.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -0.53 | **-5.21** | -13.1 / -4.7 / 0.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3009` (`v3`: 825 · `v4`: 1516 · `v5`: 668)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,306,262.64` vs AEMO Baseline `A$1,074,409.48` (**+231,853.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,284,583.77` vs AEMO Baseline `A$1,052,569.42` (**+232,014.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,403.54` vs AEMO Baseline `A$38,553.94` (**-5,150.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,316,589.13` (`148.2 MWh`) vs AEMO Baseline `A$1,089,379.34` (`247.7 MWh`) (**+227,209.78**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.93 | -29.2% |
| QLD1 | 13.32 | 9.85 | -26.0% |
| SA1 | 36.91 | 31.13 | -15.7% |
| TAS1 | 14.63 | 11.62 | -20.6% |
| VIC1 | 15.13 | 12.30 | -18.7% |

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
