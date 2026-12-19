# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T06:45:00+11:00`
- **Published (Sydney):** `2026-12-20T06:37:14.108717+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `1ef8ab946360634b467b776262ed1d2b16400b968f6511293202becab291068b`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 78.90 | **63.00** | 50.4 / 63.9 / 73.2 | +0.0 MW | +100.0 MW |
| **QLD1** | 69.73 | **60.90** | 48.6 / 61.6 / 71.1 | +0.0 MW | +0.0 MW |
| **SA1** | 64.08 | **51.56** | 34.4 / 52.9 / 64.4 | +0.0 MW | +100.0 MW |
| **TAS1** | 73.19 | **66.12** | 49.7 / 67.9 / 77.0 | +0.0 MW | +100.0 MW |
| **VIC1** | 68.92 | **51.29** | 33.3 / 52.9 / 64.7 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2992` (`v3`: 825 · `v4`: 1516 · `v5`: 651)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,307,651.29` vs AEMO Baseline `A$1,070,148.55` (**+237,502.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,286,163.90` vs AEMO Baseline `A$1,048,500.16` (**+237,663.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,316.33` vs AEMO Baseline `A$38,435.89` (**-5,119.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,288,907.20` (`71.6 MWh`) vs AEMO Baseline `A$1,075,386.79` (`338.5 MWh`) (**+213,520.41**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.44 | 10.92 | -29.3% |
| QLD1 | 13.33 | 9.85 | -26.1% |
| SA1 | 37.07 | 31.27 | -15.7% |
| TAS1 | 14.65 | 11.65 | -20.5% |
| VIC1 | 15.15 | 12.34 | -18.6% |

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
