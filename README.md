# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T17:25:00+11:00`
- **Published (Sydney):** `2026-12-18T17:17:22.424052+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `e201fc5045118cc7c5ccb7617018131380c33cf4190b4beee1efb67bf42e7c35`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1725.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.12 | **115.22** | 92.2 / 114.6 / 140.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **134.49** | 106.7 / 133.0 / 166.0 | +0.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-10.15** | -17.7 / -9.3 / -5.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -30.21 | **-25.02** | -37.3 / -26.3 / -8.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -28.57 | **-25.75** | -35.2 / -25.7 / -16.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2560` (`v3`: 825 · `v4`: 1516 · `v5`: 219)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,196,841.94` vs AEMO Baseline `A$976,203.66` (**+220,638.29**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,178,057.51` vs AEMO Baseline `A$957,103.15` (**+220,954.36**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,993.64` vs AEMO Baseline `A$35,826.10` (**-4,832.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,596.65` (`531.5 MWh`) vs AEMO Baseline `A$979,853.32` (`567.2 MWh`) (**+220,743.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.41 | 11.42 | -30.4% |
| QLD1 | 14.57 | 10.63 | -27.0% |
| SA1 | 41.82 | 35.24 | -15.7% |
| TAS1 | 15.55 | 12.14 | -21.9% |
| VIC1 | 15.57 | 12.63 | -18.9% |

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
