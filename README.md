# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T15:50:00+11:00`
- **Published (Sydney):** `2027-01-02T15:43:22.033307+11:00` (**`+98s`** before interval start)
- **SHA-256 Digest:** `c97610e843a6eceaf2ffaf5f57e7830b9bb3184f2b588a9d87e04050f4f4d1c0`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1550.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -8.49 | **-5.11** | -9.3 / -5.6 / 0.7 | +0.0 MW | -100.0 MW |
| **QLD1** | -8.00 | **-7.75** | -11.4 / -8.0 / -3.2 | -100.0 MW | +0.0 MW |
| **SA1** | -98.22 | **-196.56** | -305.6 / -186.0 / -105.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-43.53** | -74.0 / -44.0 / -8.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -71.05 | **-41.34** | -60.4 / -42.3 / -19.5 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6619` (`v3`: 825 · `v4`: 1516 · `v5`: 4278)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,622,649.26` vs AEMO Baseline `A$2,147,041.34` (**+475,607.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,573,346.50` vs AEMO Baseline `A$2,101,412.47` (**+471,934.02**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,287.95` vs AEMO Baseline `A$74,713.48` (**-9,425.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,638,634.44` (`689.3 MWh`) vs AEMO Baseline `A$2,176,125.95` (`637.8 MWh`) (**+462,508.49**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.91 | -22.6% |
| QLD1 | 10.51 | 7.84 | -25.4% |
| SA1 | 26.10 | 21.24 | -18.6% |
| TAS1 | 18.99 | 13.26 | -30.2% |
| VIC1 | 21.95 | 15.63 | -28.8% |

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
