# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T00:35:00+11:00`
- **Published (Sydney):** `2026-12-19T00:27:22.081328+11:00` (**`+158s`** before interval start)
- **SHA-256 Digest:** `44e5e9be6d58820104f0199b13ec6de167dfa45c682588cda87d9737928a8997`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-0035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 126.00 | **116.27** | 105.3 / 116.7 / 126.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 109.26 | **108.30** | 100.3 / 108.4 / 115.9 | +0.0 MW | +0.0 MW |
| **SA1** | 95.66 | **91.53** | 73.8 / 92.0 / 107.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 100.72 | **88.68** | 71.4 / 90.4 / 100.3 | +100.0 MW | +100.0 MW |
| **VIC1** | 95.00 | **76.37** | 48.3 / 77.8 / 100.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2643` (`v3`: 825 · `v4`: 1516 · `v5`: 302)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,225,190.98` vs AEMO Baseline `A$986,069.66` (**+239,121.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,205,809.50` vs AEMO Baseline `A$966,544.15` (**+239,265.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,381.21` vs AEMO Baseline `A$36,296.25` (**-4,915.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,217,426.73` (`281.8 MWh`) vs AEMO Baseline `A$998,286.38` (`490.8 MWh`) (**+219,140.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.34 | 11.40 | -30.3% |
| QLD1 | 14.43 | 10.52 | -27.1% |
| SA1 | 40.71 | 34.29 | -15.8% |
| TAS1 | 15.42 | 12.02 | -22.0% |
| VIC1 | 15.47 | 12.51 | -19.1% |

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
