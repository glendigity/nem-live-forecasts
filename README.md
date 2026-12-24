# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T22:00:00+11:00`
- **Published (Sydney):** `2026-12-24T21:52:35.904325+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `d114425ce99bd227e635714606df14eaf5fb321206bc221ba1a08d10f7ffe6c3`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-2200.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 65.01 | **65.95** | 57.3 / 65.3 / 76.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **71.11** | 62.3 / 70.5 / 81.6 | +0.0 MW | +0.0 MW |
| **SA1** | 29.47 | **30.45** | 23.8 / 30.2 / 37.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 11.05 | **10.91** | 6.0 / 10.6 / 16.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.33 | **11.06** | 5.8 / 10.6 / 17.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4277` (`v3`: 825 · `v4`: 1516 · `v5`: 1936)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,878,584.27` vs AEMO Baseline `A$1,577,111.84` (**+301,472.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,846,646.20` vs AEMO Baseline `A$1,546,062.82` (**+300,583.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,283.37` vs AEMO Baseline `A$52,432.73` (**-6,149.36**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,259.58` (`731.1 MWh`) vs AEMO Baseline `A$1,594,499.63` (`647.0 MWh`) (**+300,759.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.38 | 9.88 | -26.2% |
| QLD1 | 11.53 | 8.56 | -25.7% |
| SA1 | 32.03 | 26.52 | -17.2% |
| TAS1 | 19.39 | 13.77 | -29.0% |
| VIC1 | 25.09 | 18.03 | -28.1% |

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
