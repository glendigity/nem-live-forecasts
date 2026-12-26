# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T20:10:00+11:00`
- **Published (Sydney):** `2026-12-26T20:02:19.400988+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `f9f3baab8c72e523fcbf151cf2e1c43945db1bf43fca365d9c4be8be06612271`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-2010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 113.38 | **101.78** | 92.3 / 102.3 / 109.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **100.46** | 91.9 / 100.5 / 108.9 | +0.0 MW | +0.0 MW |
| **SA1** | 93.02 | **91.14** | 78.4 / 90.8 / 105.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 86.40 | **80.51** | 67.2 / 81.4 / 90.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 73.33 | **69.36** | 56.9 / 69.8 / 80.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4791` (`v3`: 825 · `v4`: 1516 · `v5`: 2450)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,939,671.13` vs AEMO Baseline `A$1,618,823.88` (**+320,847.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,904,880.28` vs AEMO Baseline `A$1,585,325.84` (**+319,554.44**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,044.43` vs AEMO Baseline `A$55,223.78` (**-6,179.35**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,992,535.90` (`959.5 MWh`) vs AEMO Baseline `A$1,670,453.30` (`848.1 MWh`) (**+322,082.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.82 | 9.60 | -25.1% |
| QLD1 | 10.84 | 8.11 | -25.2% |
| SA1 | 29.19 | 24.23 | -17.0% |
| TAS1 | 19.77 | 13.56 | -31.4% |
| VIC1 | 23.62 | 16.96 | -28.2% |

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
