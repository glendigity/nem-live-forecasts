# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T16:30:00+11:00`
- **Published (Sydney):** `2026-12-29T16:22:44.950546+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `18460b5be85922760d0b6ad259dd4fd26928d323963832ff7b6e8b78880281e6`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-1630.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 85.68 | **98.46** | 82.8 / 98.1 / 116.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.51 | **115.94** | 95.4 / 113.7 / 144.2 | +0.0 MW | -100.0 MW |
| **SA1** | -15.42 | **-22.22** | -46.9 / -20.1 / -3.5 | -100.0 MW | -100.0 MW |
| **TAS1** | 102.43 | **110.41** | 92.3 / 107.7 / 138.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 48.00 | **112.51** | 53.1 / 108.1 / 183.5 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5570` (`v3`: 825 · `v4`: 1516 · `v5`: 3229)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,224,509.28` vs AEMO Baseline `A$1,849,943.83` (**+374,565.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,183,436.46` vs AEMO Baseline `A$1,811,279.93` (**+372,156.53**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$54,007.55` vs AEMO Baseline `A$61,576.28` (**-7,568.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,240,758.62` (`520.9 MWh`) vs AEMO Baseline `A$1,868,469.10` (`564.1 MWh`) (**+372,289.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.26 | -23.9% |
| QLD1 | 10.48 | 7.92 | -24.5% |
| SA1 | 27.80 | 22.47 | -19.2% |
| TAS1 | 19.26 | 13.31 | -30.9% |
| VIC1 | 22.93 | 16.47 | -28.2% |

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
