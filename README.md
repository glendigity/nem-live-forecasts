# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T08:20:00+11:00`
- **Published (Sydney):** `2027-01-01T08:13:17.017317+11:00` (**`+103s`** before interval start)
- **SHA-256 Digest:** `7ff36ab9138708264aabb174d0039e962c53f1c14b446277c1b2bc5d4ad992d7`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0820.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 1.16 | **4.97** | 0.4 / 4.4 / 11.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 0.00 | **-0.19** | -3.7 / -0.3 / 3.9 | +0.0 MW | +100.0 MW |
| **SA1** | -167.69 | **-67.76** | -149.4 / -61.1 / -6.6 | +0.0 MW | -100.0 MW |
| **TAS1** | -26.03 | **-2.01** | -25.9 / -7.0 / 38.0 | +0.0 MW | -100.0 MW |
| **VIC1** | -24.44 | **-5.83** | -19.6 / -6.4 / 9.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6289` (`v3`: 825 · `v4`: 1516 · `v5`: 3948)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,508,404.81` vs AEMO Baseline `A$2,077,330.84` (**+431,073.97**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,461,501.43` vs AEMO Baseline `A$2,033,553.98` (**+427,947.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,908.28` vs AEMO Baseline `A$71,789.71` (**-8,881.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,524,409.71` (`162.8 MWh`) vs AEMO Baseline `A$2,105,343.69` (`306.5 MWh`) (**+419,066.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.86 | 9.16 | -22.8% |
| QLD1 | 10.88 | 8.09 | -25.6% |
| SA1 | 26.34 | 21.39 | -18.8% |
| TAS1 | 19.38 | 13.49 | -30.4% |
| VIC1 | 22.50 | 16.16 | -28.2% |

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
