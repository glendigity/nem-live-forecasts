# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T06:05:00+11:00`
- **Published (Sydney):** `2026-12-28T05:57:13.474027+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `f857000275be18b097cfa2d08f05cc48b7846401413f93e42a71738a58492c5c`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-0605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **119.19** | 108.4 / 119.8 / 128.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **104.42** | 96.0 / 104.5 / 112.5 | +0.0 MW | +0.0 MW |
| **SA1** | 129.00 | **127.54** | 114.3 / 127.2 / 141.9 | +100.0 MW | +100.0 MW |
| **TAS1** | 115.87 | **110.16** | 100.5 / 110.7 / 117.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 125.81 | **120.67** | 110.0 / 120.8 / 130.8 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5177` (`v3`: 825 · `v4`: 1516 · `v5`: 2836)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,102,550.64` vs AEMO Baseline `A$1,726,370.91` (**+376,179.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,064,734.94` vs AEMO Baseline `A$1,690,591.07` (**+374,143.87**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,946.17` vs AEMO Baseline `A$57,991.37` (**-7,045.20**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,087,672.76` (`244.6 MWh`) vs AEMO Baseline `A$1,745,487.34` (`467.4 MWh`) (**+342,185.42**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.48 | 9.41 | -24.6% |
| QLD1 | 10.57 | 7.94 | -24.9% |
| SA1 | 27.82 | 23.02 | -17.3% |
| TAS1 | 18.91 | 13.13 | -30.6% |
| VIC1 | 22.53 | 16.22 | -28.0% |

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
