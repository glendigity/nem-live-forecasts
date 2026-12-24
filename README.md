# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T16:50:00+11:00`
- **Published (Sydney):** `2026-12-24T16:42:19.210586+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `6cabc0211dbb4980dd1035e0c53296f91130d3cd72165ea4b42ad6ffa85d955e`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 62.03 | **78.61** | 64.2 / 77.8 / 95.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **73.40** | 58.5 / 71.3 / 94.7 | +0.0 MW | -100.0 MW |
| **SA1** | -7.10 | **-8.34** | -14.2 / -7.9 / -4.1 | +0.0 MW | +0.0 MW |
| **TAS1** | -37.16 | **-16.04** | -35.5 / -19.7 / 14.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.89 | **-45.73** | -63.2 / -44.1 / -32.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4220` (`v3`: 825 · `v4`: 1516 · `v5`: 1879)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,867,481.18` vs AEMO Baseline `A$1,574,439.12` (**+293,042.06**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,835,902.92` vs AEMO Baseline `A$1,543,655.79` (**+292,247.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,047.16` vs AEMO Baseline `A$52,190.68` (**-6,143.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,887,908.54` (`717.1 MWh`) vs AEMO Baseline `A$1,588,484.16` (`435.5 MWh`) (**+299,424.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.49 | 9.97 | -26.1% |
| QLD1 | 11.58 | 8.62 | -25.5% |
| SA1 | 32.39 | 26.82 | -17.2% |
| TAS1 | 19.42 | 13.73 | -29.3% |
| VIC1 | 25.19 | 18.10 | -28.2% |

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
