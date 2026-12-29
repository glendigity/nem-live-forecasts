# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-30T08:45:00+11:00`
- **Published (Sydney):** `2026-12-30T08:37:11.764725+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `15b58ec3239b856275700e55193657c4b40b12146a1a133f0b1f458691d0e964`
- **DigiCert Timestamp Proof:** `receipts/20261230/seal-20261230-0845.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.77 | **88.00** | 76.0 / 86.8 / 104.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.00 | **78.42** | 69.7 / 77.5 / 90.4 | +0.0 MW | +0.0 MW |
| **SA1** | -5.22 | **37.97** | -7.0 / 31.9 / 102.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.08 | **-6.22** | -30.0 / -7.8 / 25.5 | +0.0 MW | +100.0 MW |
| **VIC1** | -6.62 | **-7.21** | -12.7 / -7.1 / -2.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-30 08:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5753` (`v3`: 825 · `v4`: 1516 · `v5`: 3412)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,336,715.06` vs AEMO Baseline `A$1,945,934.76` (**+390,780.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,293,844.53` vs AEMO Baseline `A$1,905,727.97` (**+388,116.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$56,511.84` vs AEMO Baseline `A$65,118.41` (**-8,606.57**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,321,593.94` (`245.6 MWh`) vs AEMO Baseline `A$1,939,005.28` (`219.0 MWh`) (**+382,588.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.10 | 9.23 | -23.7% |
| QLD1 | 10.76 | 8.07 | -25.0% |
| SA1 | 27.52 | 22.25 | -19.2% |
| TAS1 | 20.01 | 13.79 | -31.1% |
| VIC1 | 23.77 | 17.08 | -28.1% |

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
