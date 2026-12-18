# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T11:20:00+11:00`
- **Published (Sydney):** `2026-12-18T11:12:11.568831+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8763fcbdb5a3fddf0d928be448d0f78f0e46510f67be5c78f343a770eea1cae5`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1120.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.24 | **91.35** | 78.0 / 90.1 / 108.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 74.45 | **76.64** | 67.3 / 75.9 / 88.2 | +0.0 MW | +0.0 MW |
| **SA1** | -78.01 | **-57.04** | -78.1 / -59.9 / -27.6 | +0.0 MW | -100.0 MW |
| **TAS1** | -17.50 | **-19.92** | -31.3 / -19.5 / -10.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-19.92** | -33.5 / -19.1 / -9.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2489` (`v3`: 825 · `v4`: 1516 · `v5`: 148)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,177,478.60` vs AEMO Baseline `A$959,992.10` (**+217,486.50**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,159,222.50` vs AEMO Baseline `A$941,455.19` (**+217,767.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,146.29` vs AEMO Baseline `A$35,031.07` (**-4,884.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,179,572.92` (`201.6 MWh`) vs AEMO Baseline `A$962,916.06` (`208.1 MWh`) (**+216,656.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.38 | 11.27 | -31.2% |
| QLD1 | 14.31 | 10.51 | -26.5% |
| SA1 | 42.83 | 36.05 | -15.8% |
| TAS1 | 15.56 | 12.03 | -22.6% |
| VIC1 | 15.80 | 12.70 | -19.6% |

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
