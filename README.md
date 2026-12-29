# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T06:50:00+11:00`
- **Published (Sydney):** `2026-12-30T06:42:09.524982+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `11c130e99e471c845c140767008e3b50961098be3d6c8c9cd5381dbba71bbdf9`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0650.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **96.58** | 86.4 / 96.8 / 106.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 99.09 | **101.41** | 89.5 / 101.1 / 114.0 | +0.0 MW | +0.0 MW |
| **SA1** | 42.90 | **42.50** | 33.1 / 42.6 / 51.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 8.42 | **15.86** | 2.4 / 12.5 / 39.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 8.00 | **7.88** | 2.5 / 7.7 / 13.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5730` (`v3`: 825 · `v4`: 1516 · `v5`: 3389)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,339,062.59` vs AEMO Baseline `A$1,946,028.79` (**+393,033.80**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,296,297.88` vs AEMO Baseline `A$1,905,878.90` (**+390,418.99**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,367.58` vs AEMO Baseline `A$64,931.95` (**-8,564.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,327,757.23` (`226.7 MWh`) vs AEMO Baseline `A$1,946,754.15` (`230.5 MWh`) (**+381,003.08**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.11 | 9.24 | -23.7% |
| QLD1 | 10.78 | 8.08 | -25.0% |
| SA1 | 27.38 | 22.11 | -19.2% |
| TAS1 | 20.02 | 13.79 | -31.1% |
| VIC1 | 23.85 | 17.13 | -28.2% |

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
