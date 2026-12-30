# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T23:05:00+11:00`
- **Published (Sydney):** `2026-12-30T22:57:15.896547+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `8e8cb60caffae57bda5ca9b658876d375f9f60614919de462355f1a098ae2ed8`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 125.95 | **123.60** | 112.7 / 122.9 / 136.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 157.73 | **155.33** | 136.4 / 154.3 / 177.7 | +100.0 MW | +0.0 MW |
| **SA1** | 110.30 | **111.76** | 99.4 / 111.2 / 125.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 105.96 | **104.03** | 91.2 / 104.1 / 116.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 110.20 | **107.90** | 95.4 / 107.8 / 120.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5912` (`v3`: 825 · `v4`: 1516 · `v5`: 3571)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,355,672.86` vs AEMO Baseline `A$1,953,906.55` (**+401,766.31**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,311,578.91` vs AEMO Baseline `A$1,912,689.21` (**+398,889.70**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,961.09` vs AEMO Baseline `A$67,604.51` (**-8,643.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,394,813.32` (`722.3 MWh`) vs AEMO Baseline `A$2,001,558.36` (`699.2 MWh`) (**+393,254.96**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.13 | 9.33 | -23.1% |
| QLD1 | 10.98 | 8.16 | -25.6% |
| SA1 | 27.02 | 21.85 | -19.1% |
| TAS1 | 19.95 | 13.69 | -31.4% |
| VIC1 | 23.34 | 16.77 | -28.2% |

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
