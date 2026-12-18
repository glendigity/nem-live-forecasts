# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T18:00:00+11:00`
- **Published (Sydney):** `2026-12-18T17:52:30.482292+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `36ae3b265ba8e0363d6dc13790344743f0d1786dcdbe2a689f099324e5858e51`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1800.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 35.52 | **110.97** | 60.7 / 113.4 / 152.1 | +100.0 MW | -100.0 MW |
| **QLD1** | 130.87 | **136.96** | 121.0 / 136.1 / 155.3 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-9.35** | -15.4 / -8.9 / -5.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -13.62 | **-14.66** | -24.0 / -14.7 / -5.2 | -100.0 MW | -100.0 MW |
| **VIC1** | -16.43 | **-19.68** | -31.8 / -18.8 / -10.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2566` (`v3`: 825 · `v4`: 1516 · `v5`: 225)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,201,656.16` vs AEMO Baseline `A$971,888.84` (**+229,767.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,182,813.39` vs AEMO Baseline `A$952,738.33` (**+230,075.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,043.75` vs AEMO Baseline `A$35,889.13` (**-4,845.39**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,200,957.75` (`518.4 MWh`) vs AEMO Baseline `A$979,776.82` (`596.6 MWh`) (**+221,180.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.40 | 11.44 | -30.3% |
| QLD1 | 14.59 | 10.64 | -27.1% |
| SA1 | 41.73 | 35.16 | -15.7% |
| TAS1 | 15.54 | 12.14 | -21.9% |
| VIC1 | 15.56 | 12.62 | -18.9% |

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
