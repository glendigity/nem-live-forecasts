# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T02:20:00+11:00`
- **Published (Sydney):** `2027-01-02T02:12:20.930554+11:00` (**`+160s`** before interval start)
- **SHA-256 Digest:** `4d1e5a670dbb01050cf20db76b33d33337db943070adaec99dbaea40b2a5992c`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 52.71 | **66.23** | 56.2 / 66.1 / 76.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 48.09 | **62.51** | 53.4 / 62.0 / 73.1 | +0.0 MW | +0.0 MW |
| **SA1** | 71.71 | **68.24** | 56.6 / 68.5 / 79.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.04 | **75.53** | 59.8 / 76.9 / 87.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 88.90 | **76.35** | 61.3 / 77.0 / 89.9 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6474` (`v3`: 825 · `v4`: 1516 · `v5`: 4133)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,564,367.00` vs AEMO Baseline `A$2,104,735.98` (**+459,631.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,516,213.84` vs AEMO Baseline `A$2,060,040.98` (**+456,172.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,972.35` vs AEMO Baseline `A$72,780.58` (**-8,808.23**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,594,592.38` (`696.3 MWh`) vs AEMO Baseline `A$2,149,665.56` (`734.9 MWh`) (**+444,926.82**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.66 | 9.01 | -22.7% |
| QLD1 | 10.67 | 7.96 | -25.4% |
| SA1 | 26.29 | 21.27 | -19.1% |
| TAS1 | 19.11 | 13.36 | -30.1% |
| VIC1 | 22.25 | 15.87 | -28.7% |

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
