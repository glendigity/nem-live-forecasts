# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T03:45:00+11:00`
- **Published (Sydney):** `2026-12-24T03:37:14.340100+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `ff535d03bd5742286bde54316ec33f3239c3f7bb92fca3ced0dc548545bf6f0a`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.31 | **98.81** | 91.3 / 98.9 / 106.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **105.89** | 97.9 / 105.7 / 114.4 | +0.0 MW | +100.0 MW |
| **SA1** | 38.74 | **37.90** | 30.9 / 37.8 / 45.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.14 | **11.38** | -7.3 / 12.6 / 26.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.82** | -5.2 / -0.9 / 3.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4070` (`v3`: 825 · `v4`: 1516 · `v5`: 1729)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,851,054.08` vs AEMO Baseline `A$1,550,070.02` (**+300,984.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,820,540.08` vs AEMO Baseline `A$1,519,904.74` (**+300,635.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,138.06` vs AEMO Baseline `A$51,244.84` (**-6,106.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,854,399.74` (`511.0 MWh`) vs AEMO Baseline `A$1,564,543.87` (`449.3 MWh`) (**+289,855.87**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.54 | 9.95 | -26.5% |
| QLD1 | 11.63 | 8.66 | -25.5% |
| SA1 | 33.10 | 27.34 | -17.4% |
| TAS1 | 19.32 | 13.76 | -28.8% |
| VIC1 | 25.79 | 18.48 | -28.3% |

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
