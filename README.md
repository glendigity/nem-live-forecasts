# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T14:35:00+11:00`
- **Published (Sydney):** `2026-12-28T14:27:10.100170+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `f2bb75878910560372b2f6765a9693635a5aac7b07f8f1af66efa249bf6b4a9d`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1435.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **85.50** | 73.8 / 85.6 / 97.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **79.08** | 69.1 / 78.7 / 90.3 | +0.0 MW | +0.0 MW |
| **SA1** | -160.86 | **-43.19** | -145.4 / -34.9 / 28.4 | +100.0 MW | -100.0 MW |
| **TAS1** | 49.36 | **60.26** | 44.6 / 58.9 / 80.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 45.91 | **57.41** | 42.1 / 56.7 / 75.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 14:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5269` (`v3`: 825 · `v4`: 1516 · `v5`: 2928)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,123,830.67` vs AEMO Baseline `A$1,745,510.23` (**+378,320.44**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,085,401.18` vs AEMO Baseline `A$1,709,247.05` (**+376,154.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,295.54` vs AEMO Baseline `A$58,425.41` (**-7,129.87**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,770.90` (`297.9 MWh`) vs AEMO Baseline `A$1,759,898.98` (`411.3 MWh`) (**+362,871.92**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.41 | 9.37 | -24.5% |
| QLD1 | 10.51 | 7.90 | -24.9% |
| SA1 | 27.55 | 22.72 | -17.5% |
| TAS1 | 18.77 | 13.05 | -30.5% |
| VIC1 | 22.31 | 16.04 | -28.1% |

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
