# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T15:35:00+11:00`
- **Published (Sydney):** `2026-12-23T15:27:45.736475+11:00` (**`+135s`** before interval start)
- **SHA-256 Digest:** `87415632cbf9c35f39801cbbef0294b7c11bdc9585e28826875f4ef70188efd0`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1535.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **108.21** | 92.3 / 106.6 / 129.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 80.46 | **83.63** | 72.4 / 82.9 / 97.4 | +0.0 MW | -100.0 MW |
| **SA1** | -9.15 | **-10.99** | -16.2 / -10.6 / -7.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.52 | **-9.76** | -15.1 / -9.5 / -5.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.10 | **-9.16** | -15.1 / -8.8 / -4.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 15:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3923` (`v3`: 825 · `v4`: 1516 · `v5`: 1582)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,824,180.35` vs AEMO Baseline `A$1,537,213.75` (**+286,966.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,794,470.04` vs AEMO Baseline `A$1,507,766.88` (**+286,703.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,582.47` vs AEMO Baseline `A$50,659.67` (**-6,077.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,950.91` (`555.9 MWh`) vs AEMO Baseline `A$1,555,769.25` (`388.9 MWh`) (**+291,181.66**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.69 | 10.01 | -26.9% |
| QLD1 | 11.75 | 8.74 | -25.6% |
| SA1 | 34.10 | 28.13 | -17.5% |
| TAS1 | 17.91 | 13.86 | -22.6% |
| VIC1 | 26.60 | 18.98 | -28.7% |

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
