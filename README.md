# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T18:15:00+11:00`
- **Published (Sydney):** `2027-01-01T18:08:03.937736+11:00` (**`+117s`** before interval start)
- **SHA-256 Digest:** `f27105ec5b42bfb490e95227e9f0a383e74c38627cd2ce7801b697bf1e70730c`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1815.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 59.57 | **63.90** | 53.4 / 63.4 / 76.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **73.32** | 62.7 / 72.2 / 87.7 | +0.0 MW | +0.0 MW |
| **SA1** | -14.01 | **-5.83** | -14.5 / -7.5 / 8.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -19.61 | **-1.90** | -17.4 / -5.6 / 25.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.47 | **-8.26** | -17.5 / -9.5 / 5.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 18:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6378` (`v3`: 825 · `v4`: 1516 · `v5`: 4037)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,545,473.24` vs AEMO Baseline `A$2,097,818.87` (**+447,654.37**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,497,604.89` vs AEMO Baseline `A$2,053,321.42` (**+444,283.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,601.33` vs AEMO Baseline `A$72,409.03` (**-8,807.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,574,217.47` (`985.5 MWh`) vs AEMO Baseline `A$2,131,383.99` (`853.8 MWh`) (**+442,833.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.75 | 9.10 | -22.6% |
| QLD1 | 10.77 | 8.02 | -25.5% |
| SA1 | 26.60 | 21.53 | -19.1% |
| TAS1 | 19.33 | 13.50 | -30.1% |
| VIC1 | 22.52 | 16.05 | -28.7% |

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
