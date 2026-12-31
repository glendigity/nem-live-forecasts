# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T12:45:00+11:00`
- **Published (Sydney):** `2026-12-31T12:37:47.100329+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `b3943ab91baa147e01040a6ea83204637b42bb8e19dab311ed50e2de5053c69a`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.16 | **87.15** | 76.0 / 86.5 / 100.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.22 | **45.76** | 36.4 / 44.6 / 58.9 | +0.0 MW | -100.0 MW |
| **SA1** | -11.32 | **-17.43** | -31.0 / -16.0 / -8.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 0.01 | **14.52** | -1.6 / 10.7 / 43.1 | +0.0 MW | -100.0 MW |
| **VIC1** | 0.01 | **2.99** | -6.8 / 2.5 / 14.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6070` (`v3`: 825 · `v4`: 1516 · `v5`: 3729)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,861.45` vs AEMO Baseline `A$2,022,087.88` (**+391,773.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,538.57` vs AEMO Baseline `A$1,979,782.17` (**+388,756.40**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,138.12` vs AEMO Baseline `A$69,950.62` (**-8,812.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,440,508.18` (`527.9 MWh`) vs AEMO Baseline `A$2,045,001.68` (`304.6 MWh`) (**+395,506.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.00 | 9.23 | -23.1% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.74 | 21.62 | -19.2% |
| TAS1 | 19.78 | 13.67 | -30.9% |
| VIC1 | 23.02 | 16.54 | -28.2% |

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
