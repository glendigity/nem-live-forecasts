# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T18:05:00+11:00`
- **Published (Sydney):** `2026-12-30T17:57:12.924126+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `e067294ba0401d33e35816e950f91cd3acf766d9ac10af3c6e7a8ff918d6cfd0`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 73.22 | **82.91** | 70.3 / 81.6 / 100.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 182.00 | **216.46** | 183.9 / 213.0 / 260.7 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-4.84** | -10.3 / -5.5 / 3.0 | -100.0 MW | +0.0 MW |
| **TAS1** | -7.55 | **3.58** | -9.6 / 0.8 / 26.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.00 | **-0.67** | -12.5 / -1.7 / 14.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5855` (`v3`: 825 · `v4`: 1516 · `v5`: 3514)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,320,637.00` vs AEMO Baseline `A$1,935,352.04` (**+385,284.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,276,997.98` vs AEMO Baseline `A$1,894,560.45` (**+382,437.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,296.55` vs AEMO Baseline `A$66,895.97` (**-8,599.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,354,854.03` (`771.0 MWh`) vs AEMO Baseline `A$1,962,397.64` (`674.5 MWh`) (**+392,456.38**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.04 | 9.31 | -22.7% |
| QLD1 | 10.88 | 8.09 | -25.7% |
| SA1 | 27.19 | 21.99 | -19.1% |
| TAS1 | 20.01 | 13.70 | -31.6% |
| VIC1 | 23.47 | 16.85 | -28.2% |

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
