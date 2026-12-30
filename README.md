# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T05:10:00+11:00`
- **Published (Sydney):** `2026-12-31T05:03:04.976141+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `6d2a2c2314d7bf4555044c2e8ed0cad2afc3e7560a16eb03447478963519a0b5`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 117.65 | **111.16** | 101.7 / 111.1 / 121.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.73 | **101.87** | 94.3 / 101.5 / 110.5 | +0.0 MW | +0.0 MW |
| **SA1** | 110.99 | **111.40** | 98.6 / 110.8 / 126.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 105.41 | **101.30** | 91.2 / 101.6 / 110.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 112.68 | **108.78** | 97.9 / 108.4 / 120.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5983` (`v3`: 825 · `v4`: 1516 · `v5`: 3642)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,392,987.89` vs AEMO Baseline `A$1,969,786.79` (**+423,201.10**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,348,558.52` vs AEMO Baseline `A$1,928,424.03` (**+420,134.49**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,419.40` vs AEMO Baseline `A$69,243.96` (**-8,824.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,058.40` (`391.9 MWh`) vs AEMO Baseline `A$2,007,425.51` (`574.9 MWh`) (**+390,632.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.07 | 9.27 | -23.2% |
| QLD1 | 11.00 | 8.17 | -25.7% |
| SA1 | 26.83 | 21.69 | -19.2% |
| TAS1 | 19.82 | 13.60 | -31.4% |
| VIC1 | 23.18 | 16.65 | -28.2% |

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
