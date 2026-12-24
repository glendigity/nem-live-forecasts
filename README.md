# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T17:50:00+11:00`
- **Published (Sydney):** `2026-12-24T17:42:43.402142+11:00` (**`+137s`** before interval start)
- **SHA-256 Digest:** `42722c10b28c94497c861be0ecba1a178625ce236d5010b864cd576f6b30f60e`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 67.96 | **79.25** | 67.0 / 78.5 / 93.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 62.01 | **80.99** | 65.9 / 79.4 / 100.9 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-8.46** | -15.6 / -7.8 / -3.9 | -100.0 MW | -100.0 MW |
| **TAS1** | -46.53 | **-36.56** | -57.3 / -39.3 / -6.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.35 | **-45.67** | -61.3 / -45.6 / -29.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4232` (`v3`: 825 · `v4`: 1516 · `v5`: 1891)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,869,896.48` vs AEMO Baseline `A$1,574,556.70` (**+295,339.78**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,838,268.21` vs AEMO Baseline `A$1,543,756.70` (**+294,511.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,127.66` vs AEMO Baseline `A$52,277.62` (**-6,149.96**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,889,926.18` (`696.3 MWh`) vs AEMO Baseline `A$1,585,720.94` (`450.9 MWh`) (**+304,205.25**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.95 | -26.1% |
| QLD1 | 11.58 | 8.61 | -25.7% |
| SA1 | 32.31 | 26.75 | -17.2% |
| TAS1 | 19.45 | 13.79 | -29.1% |
| VIC1 | 25.21 | 18.10 | -28.2% |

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
