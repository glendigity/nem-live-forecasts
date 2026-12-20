# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T21:40:00+11:00`
- **Published (Sydney):** `2026-12-20T21:32:08.694027+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `86a061e0afe1a41829215b9f29027fa7ae2ff80ad313c55db3d6ce7d21991091`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 89.40 | **84.07** | 77.6 / 84.5 / 89.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **79.19** | 74.0 / 79.2 / 84.3 | +0.0 MW | +0.0 MW |
| **SA1** | 104.53 | **107.63** | 95.7 / 107.1 / 121.1 | +100.0 MW | +0.0 MW |
| **TAS1** | 89.94 | **91.85** | 84.2 / 91.5 / 100.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.45 | **100.00** | 90.0 / 99.6 / 111.4 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3166` (`v3`: 825 · `v4`: 1516 · `v5`: 825)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,351,959.39` vs AEMO Baseline `A$1,101,928.82` (**+250,030.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,328,954.02` vs AEMO Baseline `A$1,078,877.93` (**+250,076.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,867.54` vs AEMO Baseline `A$41,275.39` (**-5,407.86**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,395.33` (`537.6 MWh`) vs AEMO Baseline `A$1,129,979.34` (`611.5 MWh`) (**+236,415.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.07 | 10.78 | -28.5% |
| QLD1 | 12.99 | 9.66 | -25.7% |
| SA1 | 35.66 | 29.98 | -15.9% |
| TAS1 | 15.25 | 11.88 | -22.1% |
| VIC1 | 16.26 | 12.51 | -23.1% |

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
