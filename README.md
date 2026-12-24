# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T01:40:00+11:00`
- **Published (Sydney):** `2026-12-25T01:32:12.941641+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `f9be9697f98284bea71da72459515b4d8f8c092a08fff42333a80e711eddeee3`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.77 | **72.33** | 65.1 / 72.3 / 79.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.16 | **69.23** | 62.8 / 69.1 / 75.8 | +0.0 MW | +0.0 MW |
| **SA1** | 61.75 | **44.77** | 24.7 / 45.1 / 63.8 | +0.0 MW | +100.0 MW |
| **TAS1** | 67.84 | **25.35** | -4.5 / 26.7 / 53.0 | +0.0 MW | +100.0 MW |
| **VIC1** | 63.69 | **20.80** | -3.1 / 20.5 / 47.0 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4317` (`v3`: 825 · `v4`: 1516 · `v5`: 1976)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,882,795.18` vs AEMO Baseline `A$1,578,040.85` (**+304,754.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,850,740.45` vs AEMO Baseline `A$1,546,975.16` (**+303,765.28**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,417.22` vs AEMO Baseline `A$52,566.79` (**-6,149.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,899,883.60` (`604.5 MWh`) vs AEMO Baseline `A$1,600,155.09` (`628.9 MWh`) (**+299,728.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.29 | 9.82 | -26.1% |
| QLD1 | 11.48 | 8.52 | -25.8% |
| SA1 | 31.78 | 26.31 | -17.2% |
| TAS1 | 19.26 | 13.70 | -28.9% |
| VIC1 | 24.90 | 17.91 | -28.1% |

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
