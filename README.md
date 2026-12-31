# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T07:05:00+11:00`
- **Published (Sydney):** `2027-01-01T06:57:17.099686+11:00` (**`+163s`** before interval start)
- **SHA-256 Digest:** `80185aecbfc84d6beb80eb572e78fb3c22d838b860314d81bbe0e863f5d42837`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 54.06 | **30.10** | 13.3 / 30.3 / 46.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 47.48 | **24.09** | 5.8 / 24.3 / 42.2 | +0.0 MW | +0.0 MW |
| **SA1** | 54.95 | **35.51** | 12.5 / 36.3 / 56.3 | +0.0 MW | +100.0 MW |
| **TAS1** | 58.02 | **47.27** | 25.4 / 49.1 / 63.9 | +0.0 MW | +100.0 MW |
| **VIC1** | 54.30 | **38.82** | 20.9 / 39.3 / 55.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6272` (`v3`: 825 · `v4`: 1516 · `v5`: 3931)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,500,680.52` vs AEMO Baseline `A$2,072,043.66` (**+428,636.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,454,010.28` vs AEMO Baseline `A$2,028,416.80` (**+425,593.48**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,665.89` vs AEMO Baseline `A$71,616.65` (**-8,950.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,498,696.69` (`248.4 MWh`) vs AEMO Baseline `A$2,094,337.95` (`419.0 MWh`) (**+404,358.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.15 | -22.8% |
| QLD1 | 10.87 | 8.09 | -25.6% |
| SA1 | 26.37 | 21.43 | -18.7% |
| TAS1 | 19.39 | 13.48 | -30.5% |
| VIC1 | 22.52 | 16.18 | -28.2% |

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
