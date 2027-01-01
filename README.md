# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T13:15:00+11:00`
- **Published (Sydney):** `2027-01-01T13:08:23.510193+11:00` (**`+97s`** before interval start)
- **SHA-256 Digest:** `e336dfbf11d4334d4f04effc3f2a55536c4e44be6491b1807b70e40533bc41f7`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1315.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -12.98 | **-8.41** | -13.3 / -8.8 / -2.3 | +0.0 MW | +0.0 MW |
| **QLD1** | -13.20 | **-11.44** | -15.7 / -11.7 / -6.1 | -100.0 MW | +0.0 MW |
| **SA1** | -80.05 | **-112.52** | -178.2 / -103.3 / -71.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -30.67 | **-26.74** | -40.3 / -28.3 / -7.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -28.88 | **-31.15** | -44.0 / -31.0 / -18.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6336` (`v3`: 825 · `v4`: 1516 · `v5`: 3995)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,534,508.27` vs AEMO Baseline `A$2,092,161.90` (**+442,346.38**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,487,132.34` vs AEMO Baseline `A$2,048,044.84` (**+439,087.51**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,202.45` vs AEMO Baseline `A$72,081.91` (**-8,879.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,550,334.80` (`565.0 MWh`) vs AEMO Baseline `A$2,120,126.75` (`536.5 MWh`) (**+430,208.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.80 | 9.12 | -22.7% |
| QLD1 | 10.81 | 8.04 | -25.6% |
| SA1 | 26.52 | 21.43 | -19.2% |
| TAS1 | 19.32 | 13.50 | -30.1% |
| VIC1 | 22.37 | 16.08 | -28.1% |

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
