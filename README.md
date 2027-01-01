# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T06:45:00+11:00`
- **Published (Sydney):** `2027-01-02T06:37:09.547993+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `25e156dd48e99ffd436d0eec1f7012257aca0e039b27f3cc01aba32fb0608509`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 75.14 | **41.32** | 23.9 / 41.7 / 58.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 49.95 | **3.80** | -15.0 / 2.7 / 27.4 | +0.0 MW | +0.0 MW |
| **SA1** | 72.92 | **59.73** | 42.9 / 60.6 / 74.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 73.74 | **70.19** | 52.2 / 70.8 / 87.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 75.57 | **70.05** | 58.3 / 70.2 / 81.6 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6527` (`v3`: 825 · `v4`: 1516 · `v5`: 4186)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,594,573.71` vs AEMO Baseline `A$2,122,701.62` (**+471,872.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,545,989.91` vs AEMO Baseline `A$2,077,748.29` (**+468,241.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,891.07` vs AEMO Baseline `A$74,372.45` (**-9,481.38**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,504.85` (`229.2 MWh`) vs AEMO Baseline `A$2,151,668.74` (`454.7 MWh`) (**+444,836.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.97 | -22.7% |
| QLD1 | 10.62 | 7.92 | -25.4% |
| SA1 | 26.12 | 21.13 | -19.1% |
| TAS1 | 19.02 | 13.30 | -30.1% |
| VIC1 | 22.14 | 15.79 | -28.7% |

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
