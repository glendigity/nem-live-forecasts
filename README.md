# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T13:10:00+11:00`
- **Published (Sydney):** `2026-12-30T13:02:44.175581+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `3f5b9c7bdb3422e3ef20cd18cc53b3703073a15fdac6c85afc30b9dbca9bfcf2`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.50 | **90.79** | 80.0 / 90.1 / 104.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.03 | **73.97** | 65.8 / 73.0 / 85.5 | +0.0 MW | -100.0 MW |
| **SA1** | -20.00 | **-21.33** | -27.2 / -21.1 / -16.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-7.96** | -12.9 / -8.1 / -2.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -9.95 | **-9.73** | -14.5 / -9.8 / -4.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5798` (`v3`: 825 · `v4`: 1516 · `v5`: 3457)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,335,429.70` vs AEMO Baseline `A$1,943,876.18` (**+391,553.52**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,292,473.31` vs AEMO Baseline `A$1,903,636.06` (**+388,837.25**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$57,499.75` vs AEMO Baseline `A$66,108.58` (**-8,608.83**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,339,260.73` (`258.8 MWh`) vs AEMO Baseline `A$1,956,404.75` (`233.0 MWh`) (**+382,855.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.05 | 9.25 | -23.3% |
| QLD1 | 10.72 | 8.04 | -25.0% |
| SA1 | 27.42 | 22.17 | -19.2% |
| TAS1 | 20.04 | 13.72 | -31.6% |
| VIC1 | 23.63 | 16.98 | -28.1% |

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
