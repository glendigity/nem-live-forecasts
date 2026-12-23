# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T16:10:00+11:00`
- **Published (Sydney):** `2026-12-23T16:02:42.984571+11:00` (**`+138s`** before interval start)
- **SHA-256 Digest:** `f95eb3e1446ad5e6d08f44869290dc211e6bf53a0b971127e35e3aae55001059`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.22 | **98.82** | 81.5 / 98.2 / 118.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.75 | **83.97** | 68.7 / 82.1 / 105.5 | -100.0 MW | -100.0 MW |
| **SA1** | -44.88 | **-23.39** | -43.4 / -25.4 / 2.3 | -100.0 MW | -100.0 MW |
| **TAS1** | -7.05 | **-12.93** | -22.8 / -12.2 / -5.6 | +0.0 MW | -100.0 MW |
| **VIC1** | -6.62 | **-14.05** | -25.2 / -13.0 / -6.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3929` (`v3`: 825 · `v4`: 1516 · `v5`: 1588)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,824,802.68` vs AEMO Baseline `A$1,535,957.34` (**+288,845.34**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,795,042.37` vs AEMO Baseline `A$1,506,452.13` (**+288,590.24**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,602.92` vs AEMO Baseline `A$50,681.85` (**-6,078.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,846,572.44` (`551.9 MWh`) vs AEMO Baseline `A$1,555,802.41` (`409.2 MWh`) (**+290,770.03**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.68 | 10.01 | -26.9% |
| QLD1 | 11.74 | 8.74 | -25.6% |
| SA1 | 34.05 | 28.09 | -17.5% |
| TAS1 | 17.91 | 13.85 | -22.7% |
| VIC1 | 26.57 | 18.95 | -28.7% |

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
