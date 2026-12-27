# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T16:45:00+11:00`
- **Published (Sydney):** `2026-12-27T16:37:13.798041+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `4f8790cc963bd986fcf07679db6a24a172e00b3afec7719a9ad173036186bff3`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -1.56 | **53.97** | 24.5 / 55.8 / 78.0 | +0.0 MW | -100.0 MW |
| **QLD1** | -1.32 | **63.28** | 30.0 / 64.8 / 91.3 | +0.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-11.00** | -22.6 / -11.6 / 2.9 | -100.0 MW | +0.0 MW |
| **TAS1** | -5.28 | **15.38** | 0.7 / 12.9 / 38.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -5.02 | **15.14** | 1.2 / 13.2 / 35.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5025` (`v3`: 825 · `v4`: 1516 · `v5`: 2684)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,023,789.49` vs AEMO Baseline `A$1,676,715.93` (**+347,073.56**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,986,864.76` vs AEMO Baseline `A$1,641,606.22` (**+345,258.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$50,045.11` vs AEMO Baseline `A$56,493.82` (**-6,448.70**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,053,903.27` (`925.2 MWh`) vs AEMO Baseline `A$1,711,834.37` (`819.4 MWh`) (**+342,068.91**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.53 | 9.47 | -24.5% |
| QLD1 | 10.61 | 7.98 | -24.8% |
| SA1 | 28.21 | 23.40 | -17.1% |
| TAS1 | 19.17 | 13.28 | -30.7% |
| VIC1 | 22.82 | 16.43 | -28.0% |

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
