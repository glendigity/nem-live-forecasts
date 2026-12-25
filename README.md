# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T12:25:00+11:00`
- **Published (Sydney):** `2026-12-25T12:17:10.385912+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `cb66eb853dcd33574adbbcb462b92b94c3badbc31f8a9642eca5e8fce6616080`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1225.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.65 | **50.69** | 44.3 / 50.4 / 58.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.56 | **-8.49** | -12.0 / -8.4 / -5.4 | +0.0 MW | +0.0 MW |
| **SA1** | -75.01 | **-73.99** | -81.9 / -73.8 / -67.0 | +0.0 MW | -100.0 MW |
| **TAS1** | -56.67 | **-56.33** | -71.3 / -57.3 / -37.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -68.03 | **-65.19** | -75.9 / -64.7 / -56.4 | +0.0 MW | -17.6 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4443` (`v3`: 825 · `v4`: 1516 · `v5`: 2102)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,904,571.69` vs AEMO Baseline `A$1,593,102.45` (**+311,469.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,871,801.26` vs AEMO Baseline `A$1,561,320.10` (**+310,481.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,059.18` vs AEMO Baseline `A$53,184.74` (**-6,125.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,919,573.87` (`562.0 MWh`) vs AEMO Baseline `A$1,614,526.79` (`453.6 MWh`) (**+305,047.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.16 | 9.79 | -25.6% |
| QLD1 | 11.28 | 8.40 | -25.5% |
| SA1 | 31.07 | 25.76 | -17.1% |
| TAS1 | 19.37 | 13.72 | -29.2% |
| VIC1 | 24.84 | 17.79 | -28.4% |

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
