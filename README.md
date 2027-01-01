# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T16:35:00+11:00`
- **Published (Sydney):** `2027-01-01T16:28:55.170190+11:00` (**`+65s`** before interval start)
- **SHA-256 Digest:** `c2b395c26bc918b78b62b259f1fc411e8e5e066fd583281e2899f7d9c90e9bf0`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.33 | **-1.71** | -6.9 / -2.3 / 5.4 | +0.0 MW | -100.0 MW |
| **QLD1** | -6.00 | **-2.35** | -7.1 / -3.1 / 5.0 | -100.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-51.71** | -66.9 / -51.6 / -36.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -56.94 | **-31.84** | -59.4 / -31.6 / -2.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -359.78 | **-40.96** | -122.9 / -37.5 / 17.3 | +100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6357` (`v3`: 825 · `v4`: 1516 · `v5`: 4016)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,537,013.48` vs AEMO Baseline `A$2,094,841.33` (**+442,172.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,489,529.22` vs AEMO Baseline `A$2,050,632.61` (**+438,896.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,343.79` vs AEMO Baseline `A$72,224.29` (**-8,880.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,552,873.01` (`631.4 MWh`) vs AEMO Baseline `A$2,122,856.89` (`587.6 MWh`) (**+430,016.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.77 | 9.11 | -22.6% |
| QLD1 | 10.78 | 8.02 | -25.6% |
| SA1 | 26.60 | 21.51 | -19.1% |
| TAS1 | 19.32 | 13.49 | -30.2% |
| VIC1 | 22.36 | 16.05 | -28.2% |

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
