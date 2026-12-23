# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T06:15:00+11:00`
- **Published (Sydney):** `2026-12-24T06:07:11.014470+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `347880415fcbb5fc3754f82f25a7cd182628f78932ed98b463e69aa7ed7257a5`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0615.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 107.38 | **99.43** | 90.0 / 99.8 / 108.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 105.10 | **105.38** | 95.8 / 105.3 / 115.1 | +100.0 MW | +0.0 MW |
| **SA1** | 40.17 | **39.22** | 31.2 / 39.2 / 47.0 | +0.0 MW | +100.0 MW |
| **TAS1** | 25.06 | **14.80** | -2.5 / 15.8 / 29.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **1.26** | -3.0 / 0.8 / 6.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4100` (`v3`: 825 · `v4`: 1516 · `v5`: 1759)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,691.26` vs AEMO Baseline `A$1,558,156.11` (**+299,535.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,074.11` vs AEMO Baseline `A$1,527,890.83` (**+299,183.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,275.17` vs AEMO Baseline `A$51,389.18` (**-6,114.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,854,051.14` (`432.5 MWh`) vs AEMO Baseline `A$1,564,425.12` (`357.5 MWh`) (**+289,626.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.90 | -26.5% |
| QLD1 | 11.58 | 8.62 | -25.5% |
| SA1 | 32.89 | 27.17 | -17.4% |
| TAS1 | 19.50 | 13.81 | -29.2% |
| VIC1 | 25.60 | 18.35 | -28.3% |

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
