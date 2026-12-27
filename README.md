# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T22:50:00+11:00`
- **Published (Sydney):** `2026-12-27T22:42:09.988012+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `85bcb6fc67196a4b5350ed12e67eb5cd4f2e48e979fa700d5057734a757661a5`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2250.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 121.29 | **107.59** | 96.4 / 108.3 / 116.9 | +100.0 MW | +0.0 MW |
| **QLD1** | 103.85 | **103.43** | 94.6 / 103.5 / 112.1 | +100.0 MW | +0.0 MW |
| **SA1** | 112.54 | **105.87** | 92.9 / 106.1 / 118.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 103.33 | **94.27** | 82.8 / 95.1 / 103.0 | +0.0 MW | +100.0 MW |
| **VIC1** | 112.55 | **102.54** | 90.8 / 103.0 / 112.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5094` (`v3`: 825 · `v4`: 1516 · `v5`: 2753)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,046,440.30` vs AEMO Baseline `A$1,691,148.77` (**+355,291.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,009,114.82` vs AEMO Baseline `A$1,655,668.92` (**+353,445.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,590.79` vs AEMO Baseline `A$57,125.71` (**-6,534.91**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,583.05` (`759.6 MWh`) vs AEMO Baseline `A$1,743,529.96` (`792.8 MWh`) (**+344,053.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.55 | 9.46 | -24.7% |
| QLD1 | 10.65 | 7.99 | -24.9% |
| SA1 | 27.98 | 23.23 | -17.0% |
| TAS1 | 19.05 | 13.23 | -30.6% |
| VIC1 | 22.66 | 16.35 | -27.9% |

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
