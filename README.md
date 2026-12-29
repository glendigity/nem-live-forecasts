# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T06:20:00+11:00`
- **Published (Sydney):** `2026-12-30T06:12:10.151416+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `72446f206c30d472c343bd9b8ca2e5c55b28316ff2546176396f155e3bbcbb0c`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0620.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.00 | **102.95** | 94.2 / 103.0 / 111.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 103.09 | **106.31** | 97.0 / 106.0 / 116.3 | +0.0 MW | +0.0 MW |
| **SA1** | 45.59 | **48.21** | 35.9 / 48.0 / 61.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 50.09 | **38.10** | 23.4 / 39.5 / 48.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 10.50 | **13.10** | 5.1 / 12.0 / 24.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5725` (`v3`: 825 · `v4`: 1516 · `v5`: 3384)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,338,478.72` vs AEMO Baseline `A$1,945,091.97` (**+393,386.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,295,738.82` vs AEMO Baseline `A$1,904,957.49` (**+390,781.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,337.55` vs AEMO Baseline `A$64,892.59` (**-8,555.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,326,860.14` (`236.9 MWh`) vs AEMO Baseline `A$1,945,834.41` (`247.2 MWh`) (**+381,025.73**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.12 | 9.25 | -23.7% |
| QLD1 | 10.78 | 8.08 | -25.0% |
| SA1 | 27.39 | 22.12 | -19.2% |
| TAS1 | 20.01 | 13.78 | -31.1% |
| VIC1 | 23.86 | 17.14 | -28.2% |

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
