# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T02:25:00+11:00`
- **Published (Sydney):** `2026-12-24T02:18:18.844114+11:00` (**`+102s`** before interval start)
- **SHA-256 Digest:** `be50797f9eaf1de814c2f0e4011bf9581cb667f6dda4ccf62ab0831e35723a68`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 93.29 | **88.57** | 81.4 / 88.7 / 95.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **93.62** | 86.1 / 93.5 / 101.5 | +0.0 MW | +0.0 MW |
| **SA1** | 31.21 | **29.37** | 22.2 / 29.4 / 36.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **6.61** | -14.5 / 6.2 / 31.1 | +0.0 MW | +100.0 MW |
| **VIC1** | -6.10 | **-6.87** | -10.8 / -6.9 / -2.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4053` (`v3`: 825 · `v4`: 1516 · `v5`: 1712)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,842,278.40` vs AEMO Baseline `A$1,545,327.30` (**+296,951.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,811,900.67` vs AEMO Baseline `A$1,515,220.36` (**+296,680.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,073.51` vs AEMO Baseline `A$51,179.40` (**-6,105.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,856,767.54` (`619.4 MWh`) vs AEMO Baseline `A$1,565,722.86` (`512.5 MWh`) (**+291,044.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.58 | 9.98 | -26.5% |
| QLD1 | 11.66 | 8.69 | -25.5% |
| SA1 | 33.22 | 27.43 | -17.4% |
| TAS1 | 19.15 | 13.77 | -28.1% |
| VIC1 | 25.88 | 18.54 | -28.4% |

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
