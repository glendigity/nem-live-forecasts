# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T13:10:00+11:00`
- **Published (Sydney):** `2026-12-21T13:02:10.278414+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `ea1063433ce988af3655891b345e8b75556ff4775f10c95f3f15e7744bccefdc`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **51.80** | 40.0 / 52.5 / 61.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 0.02 | **24.15** | 9.4 / 21.4 / 47.0 | +0.0 MW | +0.0 MW |
| **SA1** | 160.01 | **56.42** | 9.2 / 50.7 / 127.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.82 | **11.61** | -1.8 / 9.4 / 32.2 | -100.0 MW | -100.0 MW |
| **VIC1** | -6.10 | **10.65** | -1.4 / 9.8 / 25.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3347` (`v3`: 825 · `v4`: 1516 · `v5`: 1006)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,385,820.31` vs AEMO Baseline `A$1,132,801.81` (**+253,018.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,361,878.89` vs AEMO Baseline `A$1,109,047.79` (**+252,831.11**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,272.12` vs AEMO Baseline `A$43,077.00` (**-5,804.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,397,466.50` (`408.6 MWh`) vs AEMO Baseline `A$1,147,519.26` (`250.2 MWh`) (**+249,947.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.83 | 10.66 | -28.1% |
| QLD1 | 12.70 | 9.40 | -26.0% |
| SA1 | 34.31 | 28.81 | -16.0% |
| TAS1 | 14.80 | 11.53 | -22.1% |
| VIC1 | 15.71 | 12.07 | -23.2% |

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
