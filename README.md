# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T06:10:00+11:00`
- **Published (Sydney):** `2027-01-01T06:02:09.581154+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `6c59503ad59aee219344da9992db64b6832edf39ea44d37a7a2eadda79f58544`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.01 | **80.04** | 66.5 / 79.5 / 95.7 | +100.0 MW | +100.0 MW |
| **QLD1** | 66.25 | **76.21** | 64.3 / 75.6 / 90.1 | +100.0 MW | +0.0 MW |
| **SA1** | 69.89 | **76.80** | 64.2 / 76.0 / 92.2 | +100.0 MW | +0.0 MW |
| **TAS1** | 73.82 | **77.32** | 65.9 / 76.4 / 91.7 | +100.0 MW | +100.0 MW |
| **VIC1** | 73.16 | **78.41** | 66.2 / 77.9 / 92.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6260` (`v3`: 825 · `v4`: 1516 · `v5`: 3919)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,482,583.58` vs AEMO Baseline `A$2,050,191.00` (**+432,392.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,436,171.67` vs AEMO Baseline `A$2,006,872.47` (**+429,299.20**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,658.32` vs AEMO Baseline `A$71,598.74` (**-8,940.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,501,420.70` (`528.6 MWh`) vs AEMO Baseline `A$2,099,029.15` (`753.5 MWh`) (**+402,391.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.40 | 21.46 | -18.7% |
| TAS1 | 19.41 | 13.49 | -30.5% |
| VIC1 | 22.55 | 16.20 | -28.1% |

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
