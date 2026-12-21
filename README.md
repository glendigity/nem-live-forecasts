# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T00:15:00+11:00`
- **Published (Sydney):** `2026-12-22T00:07:51.104705+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `7074f0128ca9b0a5e98480fd9a359d0502dd0224a39f1ac03e0f877f7206d556`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-0015.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 110.99 | **95.53** | 81.3 / 96.5 / 107.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 93.83 | **89.20** | 78.1 / 89.7 / 98.6 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **91.62** | 63.6 / 92.8 / 116.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 55.93 | **60.25** | 51.8 / 59.1 / 72.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.00 | **36.20** | 22.1 / 34.7 / 53.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3476` (`v3`: 825 · `v4`: 1516 · `v5`: 1135)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,267.67` vs AEMO Baseline `A$1,239,354.27` (**+255,913.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,469,955.17` vs AEMO Baseline `A$1,214,275.05` (**+255,680.12**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,665.67` vs AEMO Baseline `A$44,662.16` (**-5,996.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,501,941.43` (`350.7 MWh`) vs AEMO Baseline `A$1,255,168.40` (`395.5 MWh`) (**+246,773.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.56 | 10.51 | -27.8% |
| QLD1 | 12.56 | 9.28 | -26.1% |
| SA1 | 34.47 | 28.41 | -17.6% |
| TAS1 | 16.38 | 12.59 | -23.2% |
| VIC1 | 17.82 | 13.19 | -26.0% |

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
