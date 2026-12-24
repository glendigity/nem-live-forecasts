# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T11:35:00+11:00`
- **Published (Sydney):** `2026-12-24T11:27:12.878073+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `15ac0418eec022c69f16b52b99beca5e5aba74762234da93edeaa659d55fb360`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 17.67 | **31.20** | 19.1 / 29.3 / 49.1 | -100.0 MW | +0.0 MW |
| **QLD1** | 15.72 | **19.35** | 12.8 / 18.3 / 29.5 | +0.0 MW | +0.0 MW |
| **SA1** | -5.24 | **-6.68** | -12.3 / -6.5 / -1.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.07 | **-8.76** | -30.8 / -9.2 / 15.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -12.11 | **-11.36** | -17.2 / -11.6 / -4.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4158` (`v3`: 825 · `v4`: 1516 · `v5`: 1817)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,980.49` vs AEMO Baseline `A$1,562,006.69` (**+295,973.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,826,756.18` vs AEMO Baseline `A$1,531,531.83` (**+295,224.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,663.94` vs AEMO Baseline `A$51,801.57` (**-6,137.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,440.30` (`557.9 MWh`) vs AEMO Baseline `A$1,582,198.50` (`297.4 MWh`) (**+291,241.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.54 | 9.96 | -26.4% |
| QLD1 | 11.60 | 8.65 | -25.4% |
| SA1 | 32.84 | 27.17 | -17.3% |
| TAS1 | 19.50 | 13.76 | -29.4% |
| VIC1 | 25.38 | 18.20 | -28.3% |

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
