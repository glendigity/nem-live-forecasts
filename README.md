# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T17:20:00+11:00`
- **Published (Sydney):** `2027-01-01T17:12:26.769109+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `4c3e7756cb95056fd7f4694472557223cf139dd4f3ddc0dfdd4b9ef7e3b73f0a`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1720.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.10 | **1.25** | -4.8 / 0.1 / 11.1 | -100.0 MW | -100.0 MW |
| **QLD1** | -5.19 | **1.57** | -6.0 / -0.3 / 15.3 | -100.0 MW | -100.0 MW |
| **SA1** | -51.69 | **-26.35** | -49.9 / -26.7 / -1.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -20.27 | **-15.40** | -24.5 / -16.7 / -2.1 | -100.0 MW | +0.0 MW |
| **VIC1** | -19.03 | **-17.81** | -25.1 / -17.9 / -10.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6366` (`v3`: 825 · `v4`: 1516 · `v5`: 4025)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,543,117.67` vs AEMO Baseline `A$2,097,439.87` (**+445,677.81**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,495,450.08` vs AEMO Baseline `A$2,053,150.75` (**+442,299.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,413.92` vs AEMO Baseline `A$72,293.70` (**-8,879.78**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,558,864.00` (`800.5 MWh`) vs AEMO Baseline `A$2,125,444.45` (`661.7 MWh`) (**+433,419.55**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.76 | 9.10 | -22.6% |
| QLD1 | 10.77 | 8.02 | -25.6% |
| SA1 | 26.61 | 21.55 | -19.0% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.51 | 16.06 | -28.7% |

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
