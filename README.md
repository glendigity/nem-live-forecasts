# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T04:45:00+11:00`
- **Published (Sydney):** `2027-01-02T04:37:12.370220+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `668a8a7077aa54de9c40e21ab47f79c201cc929620776d0ee70db44b965e4d77`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0445.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.76 | **63.75** | 56.5 / 63.9 / 70.6 | +100.0 MW | +0.0 MW |
| **QLD1** | 56.80 | **57.88** | 51.8 / 57.8 / 64.2 | +0.0 MW | +0.0 MW |
| **SA1** | 65.00 | **67.46** | 59.0 / 67.0 / 77.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.14 | **78.46** | 69.7 / 77.4 / 91.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 72.81 | **78.40** | 68.8 / 77.7 / 90.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6504` (`v3`: 825 · `v4`: 1516 · `v5`: 4163)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,572,093.74` vs AEMO Baseline `A$2,107,979.58` (**+464,114.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,523,840.58` vs AEMO Baseline `A$2,063,242.92` (**+460,597.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,176.14` vs AEMO Baseline `A$72,989.69` (**-8,813.54**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,384.21` (`587.8 MWh`) vs AEMO Baseline `A$2,154,229.22` (`689.7 MWh`) (**+443,154.99**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.62 | 8.99 | -22.7% |
| QLD1 | 10.64 | 7.94 | -25.4% |
| SA1 | 26.20 | 21.19 | -19.1% |
| TAS1 | 19.05 | 13.32 | -30.1% |
| VIC1 | 22.19 | 15.82 | -28.7% |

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
