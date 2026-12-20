# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T08:55:00+11:00`
- **Published (Sydney):** `2026-12-21T08:47:10.523834+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `19b839f0372d5f9b1187bafa15e97e2123a3250963ef380fed700807aec264e0`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0855.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 60.22 | **61.12** | 51.4 / 61.1 / 70.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 17.48 | **22.76** | 16.0 / 21.4 / 33.8 | -100.0 MW | +0.0 MW |
| **SA1** | -4.61 | **9.05** | -3.3 / 7.4 / 26.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.53 | **21.29** | 13.4 / 20.0 / 33.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.52 | **18.07** | 11.8 / 17.6 / 25.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3294` (`v3`: 825 · `v4`: 1516 · `v5`: 953)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,386,589.67` vs AEMO Baseline `A$1,131,116.01` (**+255,473.65**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,363,020.75` vs AEMO Baseline `A$1,107,639.07` (**+255,381.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,991.73` vs AEMO Baseline `A$42,772.30` (**-5,780.56**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,393,263.21` (`127.0 MWh`) vs AEMO Baseline `A$1,145,439.07` (`182.9 MWh`) (**+247,824.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.75 | 10.52 | -28.7% |
| QLD1 | 12.66 | 9.42 | -25.6% |
| SA1 | 34.58 | 29.08 | -15.9% |
| TAS1 | 14.90 | 11.60 | -22.1% |
| VIC1 | 15.83 | 12.18 | -23.0% |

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
