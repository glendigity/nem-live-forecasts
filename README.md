# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T20:25:00+11:00`
- **Published (Sydney):** `2026-12-21T20:17:12.425584+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e77e8a36f68ca41c130a991d0d7b336383b10f9fe5e7483e86523861eb6b9a0f`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.66 | **104.77** | 94.0 / 105.6 / 113.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **93.61** | 86.7 / 93.7 / 100.1 | +0.0 MW | +0.0 MW |
| **SA1** | 349.95 | **306.06** | 205.1 / 305.9 / 408.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 130.89 | **183.86** | 118.2 / 170.7 / 287.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 147.95 | **279.89** | 140.0 / 259.8 / 460.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3429` (`v3`: 825 · `v4`: 1516 · `v5`: 1088)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,437,530.44` vs AEMO Baseline `A$1,185,468.88` (**+252,061.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,412,588.81` vs AEMO Baseline `A$1,160,703.63` (**+251,885.18**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,589.78` vs AEMO Baseline `A$44,534.13` (**-5,944.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,452,939.54` (`635.9 MWh`) vs AEMO Baseline `A$1,198,178.87` (`585.5 MWh`) (**+254,760.68**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.63 | 10.59 | -27.6% |
| QLD1 | 12.68 | 9.35 | -26.2% |
| SA1 | 34.65 | 28.59 | -17.5% |
| TAS1 | 16.05 | 12.36 | -23.0% |
| VIC1 | 17.15 | 12.86 | -25.0% |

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
