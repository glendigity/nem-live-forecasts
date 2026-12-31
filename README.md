# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T09:05:00+11:00`
- **Published (Sydney):** `2027-01-01T08:58:08.195806+11:00` (**`+112s`** before interval start)
- **SHA-256 Digest:** `dfbfbeca1f0fa0bca78358198238dd40f90f466272a041a0ba92070b2e579182`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0905.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.53 | **-1.60** | -6.4 / -2.3 / 5.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-4.00** | -8.0 / -4.4 / 1.6 | +0.0 MW | +0.0 MW |
| **SA1** | -80.05 | **-62.35** | -97.2 / -61.3 / -29.5 | +0.0 MW | -100.0 MW |
| **TAS1** | -18.72 | **-6.38** | -25.8 / -12.5 / 34.4 | +0.0 MW | -100.0 MW |
| **VIC1** | -18.12 | **-16.05** | -23.9 / -16.3 / -7.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6295` (`v3`: 825 · `v4`: 1516 · `v5`: 3954)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,510,353.45` vs AEMO Baseline `A$2,079,609.29` (**+430,744.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,463,333.41` vs AEMO Baseline `A$2,035,749.09` (**+427,584.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,928.31` vs AEMO Baseline `A$71,810.03` (**-8,881.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,526,261.72` (`270.3 MWh`) vs AEMO Baseline `A$2,107,559.12` (`383.3 MWh`) (**+418,702.59**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.16 | -22.7% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.36 | 21.39 | -18.9% |
| TAS1 | 19.38 | 13.49 | -30.4% |
| VIC1 | 22.48 | 16.15 | -28.2% |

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
