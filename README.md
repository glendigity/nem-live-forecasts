# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T15:40:00+11:00`
- **Published (Sydney):** `2026-12-27T15:33:03.600331+11:00` (**`+117s`** before interval start)
- **SHA-256 Digest:** `cf9cff2c7f1dd27d9cf20aaa1b458611280705e83853628ec8649e6da9595a26`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1540.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 13.55 | **21.69** | 6.9 / 19.8 / 43.1 | +0.0 MW | -100.0 MW |
| **QLD1** | 10.82 | **11.84** | -2.4 / 10.1 / 32.5 | -100.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-3.63** | -13.9 / -4.3 / 8.7 | -100.0 MW | -100.0 MW |
| **TAS1** | 11.59 | **15.35** | 3.3 / 13.4 / 34.5 | -100.0 MW | -100.0 MW |
| **VIC1** | 10.60 | **8.97** | -3.1 / 8.5 / 22.7 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5008` (`v3`: 825 · `v4`: 1516 · `v5`: 2667)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,665.43` vs AEMO Baseline `A$1,676,009.36` (**+345,656.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,095.91` vs AEMO Baseline `A$1,641,381.51` (**+343,714.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,748.27` vs AEMO Baseline `A$56,191.43` (**-6,443.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,042,945.02` (`681.3 MWh`) vs AEMO Baseline `A$1,697,560.12` (`458.8 MWh`) (**+345,384.90**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.51 | 9.41 | -24.8% |
| QLD1 | 10.59 | 7.92 | -25.2% |
| SA1 | 28.29 | 23.45 | -17.1% |
| TAS1 | 19.17 | 13.23 | -31.0% |
| VIC1 | 22.87 | 16.45 | -28.1% |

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
