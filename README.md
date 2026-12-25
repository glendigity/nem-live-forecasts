# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T12:05:00+11:00`
- **Published (Sydney):** `2026-12-25T11:57:10.694464+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `c965edb7ba5a8fdf4916d233c3bc42a90dfb3263c6c43936c7d85509b7658390`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-1205.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 29.96 | **33.74** | 23.6 / 33.1 / 46.0 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.67 | **-9.40** | -13.2 / -9.3 / -5.8 | +0.0 MW | +0.0 MW |
| **SA1** | -55.50 | **-54.64** | -65.8 / -54.1 / -45.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -43.09 | **-46.87** | -67.9 / -46.3 / -27.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -60.02 | **-56.04** | -69.5 / -55.8 / -43.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4438` (`v3`: 825 · `v4`: 1516 · `v5`: 2097)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,904,097.06` vs AEMO Baseline `A$1,592,564.53` (**+311,532.53**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,871,333.99` vs AEMO Baseline `A$1,560,790.51` (**+310,543.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$47,023.35` vs AEMO Baseline `A$53,148.81` (**-6,125.46**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,919,070.75` (`555.3 MWh`) vs AEMO Baseline `A$1,613,961.27` (`445.9 MWh`) (**+305,109.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.15 | 9.78 | -25.7% |
| QLD1 | 11.29 | 8.41 | -25.6% |
| SA1 | 31.09 | 25.77 | -17.1% |
| TAS1 | 19.34 | 13.72 | -29.0% |
| VIC1 | 24.85 | 17.80 | -28.4% |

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
