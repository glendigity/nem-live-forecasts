# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T10:40:00+11:00`
- **Published (Sydney):** `2027-01-02T10:32:58.969156+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `81ca76ef6d0d8bc3b27691bca55c1e735845b4af0e7825b7bcc53f7683f18143`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.17 | **0.12** | -4.9 / -0.6 / 7.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -8.46 | **-9.61** | -13.9 / -9.5 / -5.6 | +0.0 MW | +0.0 MW |
| **SA1** | -89.05 | **-88.42** | -121.5 / -88.1 / -54.2 | -100.0 MW | -100.0 MW |
| **TAS1** | -19.77 | **-16.39** | -26.0 / -17.1 / -4.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.68 | **-15.52** | -24.0 / -15.9 / -5.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6569` (`v3`: 825 · `v4`: 1516 · `v5`: 4228)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,609,782.38` vs AEMO Baseline `A$2,138,500.15` (**+471,282.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,560,671.55` vs AEMO Baseline `A$2,093,080.15` (**+467,591.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,079.46` vs AEMO Baseline `A$74,561.37` (**-9,481.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,625,751.01` (`512.3 MWh`) vs AEMO Baseline `A$2,167,641.52` (`450.2 MWh`) (**+458,109.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.58 | 8.96 | -22.7% |
| QLD1 | 10.58 | 7.89 | -25.5% |
| SA1 | 26.05 | 21.09 | -19.1% |
| TAS1 | 18.94 | 13.25 | -30.0% |
| VIC1 | 22.04 | 15.71 | -28.8% |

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
