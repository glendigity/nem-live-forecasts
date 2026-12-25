# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T10:45:00+11:00`
- **Published (Sydney):** `2026-12-26T10:43:53.241634+11:00` (**`+-233s`** before interval start)
- **SHA-256 Digest:** `49ad7e71700887b6bd9c61545c68738a24487c8d650143969a8bac93c30210b1`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1045.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 8.00 | **9.68** | 3.0 / 9.3 / 17.6 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-7.55** | -11.3 / -7.5 / -4.0 | +0.0 MW | +0.0 MW |
| **SA1** | -30.01 | **-22.05** | -34.6 / -23.1 / -5.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 40.10 | **-4.97** | -23.0 / -5.3 / 15.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-18.73** | -24.2 / -18.8 / -13.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 10:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4695` (`v3`: 825 · `v4`: 1516 · `v5`: 2354)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,805.15` vs AEMO Baseline `A$1,611,532.95` (**+321,272.21**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,911.59` vs AEMO Baseline `A$1,578,824.12` (**+320,087.46**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,314.46` vs AEMO Baseline `A$54,443.50` (**-6,129.04**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,219.02` (`464.2 MWh`) vs AEMO Baseline `A$1,633,197.32` (`421.5 MWh`) (**+314,021.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.91 | 9.64 | -25.3% |
| QLD1 | 10.93 | 8.15 | -25.4% |
| SA1 | 29.66 | 24.62 | -17.0% |
| TAS1 | 19.30 | 13.57 | -29.7% |
| VIC1 | 23.94 | 17.16 | -28.3% |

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
