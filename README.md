# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T00:40:00+11:00`
- **Published (Sydney):** `2027-01-02T00:32:10.005889+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `f9442cb1a549e4d465c52dc06f1d4baefe62c7a37e14d3f221ab454f4a6e18db`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **69.64** | 61.0 / 69.4 / 79.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 59.64 | **65.61** | 58.2 / 65.2 / 74.2 | +0.0 MW | +0.0 MW |
| **SA1** | 75.14 | **74.16** | 65.4 / 74.1 / 83.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.04 | **83.31** | 71.8 / 84.1 / 92.3 | +0.0 MW | +100.0 MW |
| **VIC1** | 88.60 | **83.63** | 74.2 / 83.9 / 92.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 00:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6456` (`v3`: 825 · `v4`: 1516 · `v5`: 4115)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,562,118.92` vs AEMO Baseline `A$2,103,654.06` (**+458,464.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,513,999.10` vs AEMO Baseline `A$2,058,975.73` (**+455,023.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,924.62` vs AEMO Baseline `A$72,733.15` (**-8,808.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,159.87` (`732.5 MWh`) vs AEMO Baseline `A$2,150,232.88` (`753.0 MWh`) (**+444,927.00**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.67 | 9.03 | -22.6% |
| QLD1 | 10.69 | 7.97 | -25.4% |
| SA1 | 26.35 | 21.32 | -19.1% |
| TAS1 | 19.15 | 13.39 | -30.1% |
| VIC1 | 22.30 | 15.90 | -28.7% |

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
