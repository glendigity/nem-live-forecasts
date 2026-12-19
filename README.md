# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T01:40:00+11:00`
- **Published (Sydney):** `2026-12-20T01:32:08.731077+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `176f1cdedb08987496335142213c271c70fbe9b699a60cc13ee539ff6495e9b9`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0140.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **80.28** | 73.6 / 80.6 / 86.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.72 | **74.77** | 68.9 / 74.7 / 80.9 | +0.0 MW | +0.0 MW |
| **SA1** | 63.93 | **63.95** | 54.2 / 64.1 / 73.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 53.45 | **59.73** | 46.7 / 59.4 / 73.8 | +0.0 MW | -100.0 MW |
| **VIC1** | 33.33 | **50.66** | 31.5 / 48.9 / 74.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2937` (`v3`: 825 · `v4`: 1516 · `v5`: 596)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,292,692.54` vs AEMO Baseline `A$1,052,406.27` (**+240,286.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,271,498.90` vs AEMO Baseline `A$1,031,041.21` (**+240,457.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,039.51` vs AEMO Baseline `A$38,047.33` (**-5,007.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,291,022.06` (`323.4 MWh`) vs AEMO Baseline `A$1,077,238.88` (`612.4 MWh`) (**+213,783.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.65 | 11.07 | -29.3% |
| QLD1 | 13.53 | 10.00 | -26.1% |
| SA1 | 37.65 | 31.74 | -15.7% |
| TAS1 | 14.78 | 11.76 | -20.4% |
| VIC1 | 15.20 | 12.42 | -18.3% |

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
