# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T18:05:00+11:00`
- **Published (Sydney):** `2026-12-20T17:57:18.523314+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `5db7f822bb29bad9793b7cdd67a17a0403e85e93d2a9ecca876d1d64e013ea18`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1805.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.96 | **81.08** | 67.3 / 81.5 / 94.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.34 | **76.55** | 64.9 / 76.4 / 88.6 | +0.0 MW | +0.0 MW |
| **SA1** | -5.24 | **69.13** | 10.3 / 69.8 / 121.9 | +0.0 MW | -100.0 MW |
| **TAS1** | 16.56 | **69.97** | 30.1 / 70.5 / 107.8 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.50 | **69.98** | 37.5 / 69.7 / 101.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3119` (`v3`: 825 · `v4`: 1516 · `v5`: 778)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,314,353.71` vs AEMO Baseline `A$1,081,096.47` (**+233,257.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,291,748.35` vs AEMO Baseline `A$1,058,320.58` (**+233,427.77**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,292.01` vs AEMO Baseline `A$39,444.64` (**-5,152.63**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,344,739.79` (`904.6 MWh`) vs AEMO Baseline `A$1,112,172.96` (`809.5 MWh`) (**+232,566.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.19 | 10.87 | -28.5% |
| QLD1 | 13.12 | 9.74 | -25.8% |
| SA1 | 35.82 | 30.28 | -15.5% |
| TAS1 | 15.25 | 11.87 | -22.2% |
| VIC1 | 16.28 | 12.56 | -22.9% |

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
