# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T14:00:00+11:00`
- **Published (Sydney):** `2027-01-02T13:53:19.882831+11:00` (**`+101s`** before interval start)
- **SHA-256 Digest:** `303f48fe0de9284c3fb91561c9a65edcf6ada8291aa0e6cc8255b76f9668d512`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.67 | **-0.08** | -5.6 / -0.7 / 7.4 | +0.0 MW | +0.0 MW |
| **QLD1** | -6.00 | **-7.01** | -11.2 / -7.0 / -2.8 | +0.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-163.70** | -224.6 / -162.9 / -102.2 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-26.02** | -46.6 / -24.5 / -9.6 | +0.0 MW | +0.0 MW |
| **VIC1** | -33.18 | **-34.05** | -43.0 / -33.8 / -26.0 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6598` (`v3`: 825 · `v4`: 1516 · `v5`: 4257)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,691.29` vs AEMO Baseline `A$2,143,001.82` (**+475,689.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,569,488.52` vs AEMO Baseline `A$2,097,472.95` (**+472,015.58**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,211.55` vs AEMO Baseline `A$74,653.07` (**-9,441.52**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,700.08` (`597.1 MWh`) vs AEMO Baseline `A$2,172,126.02` (`545.6 MWh`) (**+462,574.06**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.55 | 8.93 | -22.6% |
| QLD1 | 10.54 | 7.86 | -25.4% |
| SA1 | 26.03 | 21.08 | -19.0% |
| TAS1 | 18.94 | 13.24 | -30.1% |
| VIC1 | 21.99 | 15.65 | -28.8% |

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
