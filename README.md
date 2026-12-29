# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T20:40:00+11:00`
- **Published (Sydney):** `2026-12-29T20:32:09.824311+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `acc7c5669c9c8e93f7b23befc686944793967824d78830eeda44b603dd0d50b1`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-2040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 125.95 | **114.22** | 98.0 / 114.1 / 131.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 220.00 | **259.36** | 210.3 / 253.4 / 324.3 | +100.0 MW | +0.0 MW |
| **SA1** | 19.95 | **-4.97** | -30.3 / -7.6 / 29.5 | +0.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-0.95** | -13.4 / -5.2 / 25.4 | -100.0 MW | -100.0 MW |
| **VIC1** | 42.48 | **-25.71** | -61.7 / -27.0 / 17.5 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5617` (`v3`: 825 · `v4`: 1516 · `v5`: 3276)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,324,157.13` vs AEMO Baseline `A$1,914,452.33` (**+409,704.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,282,042.80` vs AEMO Baseline `A$1,874,971.50` (**+407,071.29**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$55,558.96` vs AEMO Baseline `A$63,532.06` (**-7,973.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,306,094.91` (`294.7 MWh`) vs AEMO Baseline `A$1,933,818.35` (`464.4 MWh`) (**+372,276.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.23 | 9.32 | -23.8% |
| QLD1 | 10.72 | 8.02 | -25.2% |
| SA1 | 27.74 | 22.38 | -19.3% |
| TAS1 | 19.60 | 13.59 | -30.6% |
| VIC1 | 24.07 | 17.41 | -27.7% |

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
