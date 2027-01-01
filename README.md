# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T03:30:00+11:00`
- **Published (Sydney):** `2027-01-02T03:22:10.412457+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `28f0d1814478bd37698297133243ae5e8d6fe0e7a0f1f303b24279c2dc95d2b3`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0330.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.34 | **61.35** | 53.5 / 61.7 / 68.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.80 | **56.87** | 50.0 / 56.9 / 63.6 | +0.0 MW | +0.0 MW |
| **SA1** | 77.15 | **71.62** | 61.4 / 71.7 / 81.6 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.04 | **81.38** | 68.4 / 81.9 / 93.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 90.82 | **80.98** | 67.8 / 81.1 / 94.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6486` (`v3`: 825 · `v4`: 1516 · `v5`: 4145)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,569,473.97` vs AEMO Baseline `A$2,106,619.95` (**+462,854.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,521,254.15` vs AEMO Baseline `A$2,061,899.95` (**+459,354.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,008.51` vs AEMO Baseline `A$72,819.36` (**-8,810.85**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,541.10` (`624.0 MWh`) vs AEMO Baseline `A$2,151,040.33` (`707.8 MWh`) (**+444,500.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.64 | 9.00 | -22.7% |
| QLD1 | 10.66 | 7.95 | -25.4% |
| SA1 | 26.25 | 21.24 | -19.1% |
| TAS1 | 19.08 | 13.34 | -30.1% |
| VIC1 | 22.23 | 15.85 | -28.7% |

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
