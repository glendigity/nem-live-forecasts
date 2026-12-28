# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T18:25:00+11:00`
- **Published (Sydney):** `2026-12-28T18:17:09.708948+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `3020aa6e7472427697bdde4fff7005875cfbde6bb29d5e42a654bb4638f620ba`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1825.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.67 | **112.78** | 100.0 / 112.3 / 127.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 118.76 | **134.16** | 119.5 / 132.2 / 155.7 | +0.0 MW | +0.0 MW |
| **SA1** | 108.91 | **118.86** | 100.3 / 117.5 / 142.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 101.22 | **103.06** | 93.3 / 103.0 / 113.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 109.56 | **120.94** | 104.3 / 119.5 / 142.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5316` (`v3`: 825 · `v4`: 1516 · `v5`: 2975)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,106,602.38` vs AEMO Baseline `A$1,740,509.37` (**+366,093.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,067,681.72` vs AEMO Baseline `A$1,703,811.39` (**+363,870.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,928.69` vs AEMO Baseline `A$59,059.06` (**-7,130.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,139,023.47` (`667.1 MWh`) vs AEMO Baseline `A$1,778,952.79` (`645.0 MWh`) (**+360,070.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.37 | 9.38 | -24.1% |
| QLD1 | 10.46 | 7.87 | -24.8% |
| SA1 | 28.19 | 22.79 | -19.2% |
| TAS1 | 18.68 | 13.00 | -30.4% |
| VIC1 | 22.20 | 15.97 | -28.1% |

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
