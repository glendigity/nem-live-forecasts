# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T21:15:00+11:00`
- **Published (Sydney):** `2026-12-27T21:07:49.954734+11:00` (**`+131s`** before interval start)
- **SHA-256 Digest:** `2b0521eb9efade4ee2474f8f6c523fef1d84984c59daa9f7bd2d8324d10c034c`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-2115.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.93 | **111.23** | 102.7 / 111.3 / 119.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **112.46** | 103.8 / 111.9 / 122.8 | +0.0 MW | +0.0 MW |
| **SA1** | 105.00 | **108.45** | 97.2 / 108.1 / 121.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 100.26 | **100.36** | 90.8 / 100.6 / 109.1 | +100.0 MW | +0.0 MW |
| **VIC1** | 108.19 | **109.18** | 99.0 / 109.1 / 119.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5076` (`v3`: 825 · `v4`: 1516 · `v5`: 2735)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,040,938.33` vs AEMO Baseline `A$1,689,552.90` (**+351,385.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,003,671.18` vs AEMO Baseline `A$1,654,089.73` (**+349,581.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,559.44` vs AEMO Baseline `A$57,084.54` (**-6,525.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,088,732.97` (`822.8 MWh`) vs AEMO Baseline `A$1,743,998.23` (`810.8 MWh`) (**+344,734.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.56 | 9.47 | -24.7% |
| QLD1 | 10.66 | 8.00 | -24.9% |
| SA1 | 28.05 | 23.29 | -17.0% |
| TAS1 | 19.09 | 13.25 | -30.6% |
| VIC1 | 22.71 | 16.38 | -27.9% |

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
