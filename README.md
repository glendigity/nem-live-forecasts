# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T06:10:00+11:00`
- **Published (Sydney):** `2026-12-28T06:02:11.208961+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f78cebabc03feca1050ac1e4384729493bdcac2eaeed36d820f5acc21cd14a35`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.11 | **117.61** | 106.6 / 118.3 / 126.8 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.08 | **103.34** | 94.8 / 103.5 / 111.2 | +100.0 MW | +0.0 MW |
| **SA1** | 140.01 | **131.54** | 115.4 / 131.9 / 146.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 122.98 | **111.83** | 99.4 / 112.8 / 120.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 133.53 | **122.83** | 110.9 / 123.5 / 132.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5177` (`v3`: 825 · `v4`: 1516 · `v5`: 2836)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,102,550.64` vs AEMO Baseline `A$1,726,370.91` (**+376,179.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,064,734.94` vs AEMO Baseline `A$1,690,591.07` (**+374,143.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,946.17` vs AEMO Baseline `A$57,991.37` (**-7,045.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,672.76` (`244.6 MWh`) vs AEMO Baseline `A$1,745,487.34` (`467.4 MWh`) (**+342,185.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.48 | 9.41 | -24.6% |
| QLD1 | 10.57 | 7.94 | -24.9% |
| SA1 | 27.82 | 23.02 | -17.3% |
| TAS1 | 18.91 | 13.13 | -30.6% |
| VIC1 | 22.53 | 16.22 | -28.0% |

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
