# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T23:00:00+11:00`
- **Published (Sydney):** `2026-12-21T22:52:10.352145+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `2a59ffac84a229ff0c7ddfa4928856d153ca931b613b79c262abce7e4fd6b101`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **93.50** | 84.4 / 93.5 / 102.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.83 | **91.66** | 83.7 / 91.3 / 100.7 | +0.0 MW | +0.0 MW |
| **SA1** | 90.82 | **93.53** | 81.6 / 93.3 / 105.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 83.24 | **84.16** | 75.6 / 83.9 / 93.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 87.36 | **85.73** | 76.0 / 85.8 / 95.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3458` (`v3`: 825 · `v4`: 1516 · `v5`: 1117)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,495,830.27` vs AEMO Baseline `A$1,238,353.26` (**+257,477.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,470,549.85` vs AEMO Baseline `A$1,213,315.71` (**+257,234.15**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,590.72` vs AEMO Baseline `A$44,575.84` (**-5,985.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,492,598.41` (`335.4 MWh`) vs AEMO Baseline `A$1,248,046.44` (`407.2 MWh`) (**+244,551.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.59 | 10.54 | -27.7% |
| QLD1 | 12.60 | 9.31 | -26.1% |
| SA1 | 34.59 | 28.52 | -17.6% |
| TAS1 | 16.43 | 12.62 | -23.2% |
| VIC1 | 17.85 | 13.19 | -26.1% |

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
