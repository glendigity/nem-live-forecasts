# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T10:05:00+11:00`
- **Published (Sydney):** `2026-12-31T09:58:04.241033+11:00` (**`+116s`** before interval start)
- **SHA-256 Digest:** `779a4bb458a3721b1c50584b826ea9841a14e136b15d3e8ca06411f80086fc85`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 68.09 | **82.76** | 68.5 / 81.0 / 102.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 56.48 | **57.53** | 48.1 / 56.7 / 69.6 | +0.0 MW | +0.0 MW |
| **SA1** | -49.49 | **-15.18** | -45.6 / -15.2 / 14.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 50.10 | **22.66** | -11.1 / 23.8 / 54.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 44.08 | **12.26** | -4.2 / 11.6 / 31.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6040` (`v3`: 825 · `v4`: 1516 · `v5`: 3699)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,402,773.71` vs AEMO Baseline `A$2,009,065.30` (**+393,708.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,357,794.42` vs AEMO Baseline `A$1,967,073.76` (**+390,720.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,907.58` vs AEMO Baseline `A$69,716.90` (**-8,809.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,427,453.81` (`381.7 MWh`) vs AEMO Baseline `A$2,029,219.79` (`127.0 MWh`) (**+398,234.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.03 | 9.23 | -23.3% |
| QLD1 | 10.94 | 8.13 | -25.7% |
| SA1 | 26.73 | 21.62 | -19.1% |
| TAS1 | 19.75 | 13.59 | -31.2% |
| VIC1 | 23.07 | 16.57 | -28.2% |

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
