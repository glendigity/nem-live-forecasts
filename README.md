# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T04:45:00+11:00`
- **Published (Sydney):** `2026-12-18T04:37:11.718607+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `69d16d2d34e4efc55d3dec50522afa204d2ce9c530aa82b4e43ab927a77e9b2d`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0445.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.67 | **106.58** | 97.9 / 106.5 / 115.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **108.56** | 100.5 / 108.3 / 117.4 | +0.0 MW | +0.0 MW |
| **SA1** | 53.76 | **57.48** | 46.7 / 56.8 / 70.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 13.28 | **25.28** | 9.1 / 22.1 / 51.3 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.01 | **6.57** | -3.8 / 4.9 / 21.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2416` (`v3`: 825 · `v4`: 1516 · `v5`: 75)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,696.67` vs AEMO Baseline `A$946,802.50` (**+231,894.17**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,920.80` vs AEMO Baseline `A$928,740.59` (**+232,180.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,696.27` vs AEMO Baseline `A$34,522.65` (**-4,826.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,156,048.73` (`170.6 MWh`) vs AEMO Baseline `A$948,157.22` (`388.9 MWh`) (**+207,891.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.67 | 11.41 | -31.6% |
| QLD1 | 14.58 | 10.70 | -26.6% |
| SA1 | 43.70 | 36.77 | -15.9% |
| TAS1 | 15.72 | 12.13 | -22.9% |
| VIC1 | 15.98 | 12.86 | -19.5% |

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
