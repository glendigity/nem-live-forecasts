# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T23:35:00+11:00`
- **Published (Sydney):** `2026-12-21T23:27:17.827749+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `83be6af78bd906ecbe7706c992ed826ce3662cfa26819d22ef0a4a1bea499ce0`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **96.60** | 87.0 / 96.9 / 105.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.48 | **89.26** | 81.7 / 89.4 / 96.2 | +0.0 MW | +0.0 MW |
| **SA1** | 80.72 | **83.35** | 72.5 / 83.2 / 94.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **72.44** | 64.8 / 72.7 / 79.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 60.72 | **66.18** | 46.8 / 65.7 / 86.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3464` (`v3`: 825 · `v4`: 1516 · `v5`: 1123)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,830.27` vs AEMO Baseline `A$1,239,071.68` (**+256,758.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,470,549.85` vs AEMO Baseline `A$1,214,025.79` (**+256,524.06**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,622.21` vs AEMO Baseline `A$44,612.85` (**-5,990.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,493,620.89` (`335.4 MWh`) vs AEMO Baseline `A$1,248,654.44` (`398.2 MWh`) (**+244,966.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.57 | 10.53 | -27.8% |
| QLD1 | 12.59 | 9.30 | -26.1% |
| SA1 | 34.55 | 28.48 | -17.6% |
| TAS1 | 16.41 | 12.60 | -23.2% |
| VIC1 | 17.82 | 13.18 | -26.1% |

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
