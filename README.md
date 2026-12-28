# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T08:35:00+11:00`
- **Published (Sydney):** `2026-12-29T08:27:15.507618+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `db492bdc75ed7380bda463631bb3b0d248a85d719a1fe129f26bcfcbdd6725ac`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0835.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 71.17 | **77.46** | 67.2 / 76.3 / 91.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 72.73 | **77.75** | 69.5 / 76.6 / 89.8 | +0.0 MW | +0.0 MW |
| **SA1** | -7.01 | **-6.50** | -12.3 / -6.5 / -0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.17 | **-5.10** | -28.9 / -7.9 / 30.9 | +0.0 MW | +100.0 MW |
| **VIC1** | 70.64 | **-6.47** | -25.4 / -6.9 / 16.5 | -100.0 MW | +85.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5481` (`v3`: 825 · `v4`: 1516 · `v5`: 3140)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,190,355.13` vs AEMO Baseline `A$1,815,750.68` (**+374,604.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,150,219.57` vs AEMO Baseline `A$1,778,118.43` (**+372,101.14**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,417.03` vs AEMO Baseline `A$59,693.81` (**-7,276.77**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,189,284.38` (`258.8 MWh`) vs AEMO Baseline `A$1,825,953.61` (`234.1 MWh`) (**+363,330.77**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.25 | 9.30 | -24.1% |
| QLD1 | 10.46 | 7.91 | -24.4% |
| SA1 | 27.71 | 22.38 | -19.2% |
| TAS1 | 18.82 | 13.04 | -30.7% |
| VIC1 | 21.98 | 15.84 | -27.9% |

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
