# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T10:35:00+11:00`
- **Published (Sydney):** `2026-12-24T10:27:28.059275+11:00` (**`+152s`** before interval start)
- **SHA-256 Digest:** `4663c4f008f06481a2419baaee66b88178aae5a5c768a87efb122b95abeb099c`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 9.11 | **15.66** | 8.8 / 14.3 / 27.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 8.00 | **12.22** | 6.3 / 11.1 / 21.9 | +0.0 MW | +0.0 MW |
| **SA1** | -7.10 | **-6.99** | -12.3 / -7.1 / -1.3 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.01 | **-8.12** | -13.3 / -8.2 / -2.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.62 | **-7.26** | -12.2 / -7.2 / -2.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4147` (`v3`: 825 · `v4`: 1516 · `v5`: 1806)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,858,932.18` vs AEMO Baseline `A$1,562,113.77` (**+296,818.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,779.12` vs AEMO Baseline `A$1,531,655.58` (**+296,123.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,598.10` vs AEMO Baseline `A$51,738.71` (**-6,140.61**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,561.72` (`501.4 MWh`) vs AEMO Baseline `A$1,582,588.12` (`298.8 MWh`) (**+290,973.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.90 | -26.5% |
| QLD1 | 11.59 | 8.64 | -25.4% |
| SA1 | 32.92 | 27.23 | -17.3% |
| TAS1 | 19.51 | 13.78 | -29.4% |
| VIC1 | 25.41 | 18.22 | -28.3% |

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
