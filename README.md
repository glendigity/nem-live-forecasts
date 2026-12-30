# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T01:30:00+11:00`
- **Published (Sydney):** `2026-12-31T01:22:18.197017+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `93a0fd9a4792f1b803dc55e1bc90b6b95c6e87dc1375dea718d7dde7ca9770be`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 118.16 | **114.49** | 105.9 / 114.1 / 124.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **108.95** | 100.9 / 108.2 / 119.3 | +0.0 MW | +0.0 MW |
| **SA1** | 127.50 | **122.61** | 104.9 / 122.2 / 141.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 116.69 | **109.16** | 94.5 / 109.6 / 122.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 124.74 | **118.10** | 105.1 / 117.8 / 132.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5942` (`v3`: 825 · `v4`: 1516 · `v5`: 3601)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,384,144.32` vs AEMO Baseline `A$1,969,781.83` (**+414,362.49**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,339,814.95` vs AEMO Baseline `A$1,928,435.74` (**+411,379.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$59,698.91` vs AEMO Baseline `A$68,442.99` (**-8,744.08**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,327.41` (`483.6 MWh`) vs AEMO Baseline `A$2,006,379.38` (`576.3 MWh`) (**+391,948.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.30 | -23.1% |
| QLD1 | 11.05 | 8.20 | -25.7% |
| SA1 | 26.96 | 21.80 | -19.1% |
| TAS1 | 19.90 | 13.66 | -31.4% |
| VIC1 | 23.28 | 16.72 | -28.2% |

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
