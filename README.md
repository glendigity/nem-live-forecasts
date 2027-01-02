# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T11:30:00+11:00`
- **Published (Sydney):** `2027-01-02T11:23:35.228713+11:00` (**`+85s`** before interval start)
- **SHA-256 Digest:** `1e1802621cee7117d772e725fae419c8fd3b45950a5fffbf1939ad18c56fb4a3`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.17 | **2.17** | -3.6 / 1.1 / 11.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.50 | **-8.73** | -12.8 / -8.7 / -4.8 | +0.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-149.14** | -205.2 / -152.6 / -81.0 | -100.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-18.70** | -36.7 / -17.8 / -3.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -31.44 | **-26.17** | -38.0 / -26.8 / -12.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6574` (`v3`: 825 · `v4`: 1516 · `v5`: 4233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,614,375.14` vs AEMO Baseline `A$2,140,006.18` (**+474,368.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,565,214.31` vs AEMO Baseline `A$2,094,561.13` (**+470,653.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,094.71` vs AEMO Baseline `A$74,575.03` (**-9,480.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,630,390.74` (`558.4 MWh`) vs AEMO Baseline `A$2,169,008.16` (`468.3 MWh`) (**+461,382.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.58 | 8.95 | -22.7% |
| QLD1 | 10.57 | 7.88 | -25.5% |
| SA1 | 26.04 | 21.08 | -19.0% |
| TAS1 | 18.93 | 13.25 | -30.0% |
| VIC1 | 22.03 | 15.70 | -28.8% |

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
