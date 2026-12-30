# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T20:00:00+11:00`
- **Published (Sydney):** `2026-12-30T19:52:07.726381+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `53cce52635f509448f5663bf08977b938ebaeddbc96fe9ebe355bbc99beff7b9`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-2000.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.15 | **109.59** | 99.1 / 108.7 / 122.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 182.00 | **179.08** | 149.9 / 176.8 / 215.8 | +0.0 MW | +0.0 MW |
| **SA1** | 86.71 | **89.69** | 78.9 / 89.2 / 102.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.75 | **98.70** | 84.7 / 99.2 / 111.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.91 | **92.99** | 81.7 / 93.0 / 104.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5877` (`v3`: 825 · `v4`: 1516 · `v5`: 3536)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,343,988.40` vs AEMO Baseline `A$1,951,250.39` (**+392,738.01**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,300,004.25` vs AEMO Baseline `A$1,910,091.38` (**+389,912.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$58,487.11` vs AEMO Baseline `A$67,098.80` (**-8,611.68**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,368,454.55` (`821.7 MWh`) vs AEMO Baseline `A$1,975,578.08` (`729.0 MWh`) (**+392,876.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.16 | 9.35 | -23.1% |
| QLD1 | 10.96 | 8.13 | -25.8% |
| SA1 | 27.10 | 21.94 | -19.1% |
| TAS1 | 20.00 | 13.73 | -31.4% |
| VIC1 | 23.42 | 16.82 | -28.2% |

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
