# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T02:20:00+11:00`
- **Published (Sydney):** `2026-12-18T02:12:45.735490+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `de16da91fffccdd0a8a7795788e6f6feda9738d0f2c9e9b3a525001f1719bfe9`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 137.67 | **128.25** | 118.3 / 128.8 / 136.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 128.03 | **127.32** | 119.1 / 127.3 / 135.4 | +0.0 MW | +0.0 MW |
| **SA1** | 95.15 | **93.59** | 82.2 / 94.4 / 101.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 60.01 | **58.66** | 53.7 / 58.8 / 63.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.60 | **13.05** | 6.8 / 12.2 / 21.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2387` (`v3`: 825 · `v4`: 1516 · `v5`: 46)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,171,781.14` vs AEMO Baseline `A$940,360.86` (**+231,420.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,154,196.10` vs AEMO Baseline `A$922,423.95` (**+231,772.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,467.99` vs AEMO Baseline `A$34,259.83` (**-4,791.84**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,153,238.38` (`243.8 MWh`) vs AEMO Baseline `A$946,654.44` (`440.9 MWh`) (**+206,583.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.72 | 11.44 | -31.6% |
| QLD1 | 14.65 | 10.72 | -26.8% |
| SA1 | 44.11 | 37.12 | -15.8% |
| TAS1 | 15.74 | 12.13 | -22.9% |
| VIC1 | 15.97 | 12.82 | -19.7% |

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
