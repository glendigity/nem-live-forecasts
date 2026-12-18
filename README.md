# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T12:25:00+11:00`
- **Published (Sydney):** `2026-12-18T12:17:12.063515+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `0cea9bbc34dc848f3bdee06051f481a75662b0bb595f07a7b3a47670efa5e45c`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.23 | **96.32** | 81.4 / 95.4 / 114.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 86.24 | **98.22** | 85.1 / 97.2 / 114.0 | +0.0 MW | -100.0 MW |
| **SA1** | -49.49 | **-48.03** | -55.5 / -48.2 / -40.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -26.47 | **-35.57** | -54.9 / -33.8 / -21.8 | +0.0 MW | -100.0 MW |
| **VIC1** | -24.93 | **-35.48** | -53.7 / -33.7 / -22.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2501` (`v3`: 825 · `v4`: 1516 · `v5`: 160)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,582.93` vs AEMO Baseline `A$964,960.88` (**+213,622.05**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,310.16` vs AEMO Baseline `A$946,357.30` (**+213,952.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,294.20` vs AEMO Baseline `A$35,164.50` (**-4,870.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,187.30` (`216.9 MWh`) vs AEMO Baseline `A$964,400.74` (`186.0 MWh`) (**+216,786.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.33 | 11.25 | -31.1% |
| QLD1 | 14.31 | 10.51 | -26.5% |
| SA1 | 42.72 | 35.96 | -15.8% |
| TAS1 | 15.53 | 12.03 | -22.6% |
| VIC1 | 15.76 | 12.69 | -19.5% |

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
