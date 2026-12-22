# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T03:00:00+11:00`
- **Published (Sydney):** `2026-12-23T02:52:10.876906+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `c6487c1276abe0a7339fab693d8ad90b80f505a0c871880bb65bd4e714838ca8`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-0300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 100.05 | **98.28** | 90.4 / 98.1 / 106.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 96.07 | **101.27** | 93.6 / 100.7 / 110.3 | +0.0 MW | +0.0 MW |
| **SA1** | 76.70 | **75.18** | 56.4 / 76.3 / 90.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 80.61 | **78.48** | 70.0 / 78.9 / 85.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 84.61 | **84.90** | 74.9 / 84.8 / 94.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3780` (`v3`: 825 · `v4`: 1516 · `v5`: 1439)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,833,672.61` vs AEMO Baseline `A$1,539,106.02` (**+294,566.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,804,875.23` vs AEMO Baseline `A$1,510,447.70` (**+294,427.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$43,389.80` vs AEMO Baseline `A$49,426.79` (**-6,036.98**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,811,470.96` (`35.7 MWh`) vs AEMO Baseline `A$1,528,966.90` (`107.1 MWh`) (**+282,504.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.92 | 10.11 | -27.4% |
| QLD1 | 11.94 | 8.87 | -25.7% |
| SA1 | 35.22 | 28.98 | -17.7% |
| TAS1 | 17.90 | 14.01 | -21.7% |
| VIC1 | 27.39 | 19.48 | -28.9% |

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
