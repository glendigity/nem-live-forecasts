# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T13:05:00+11:00`
- **Published (Sydney):** `2026-12-18T12:57:14.570061+11:00` (**`+166s`** before interval start)
- **SHA-256 Digest:** `142592e119b0b058011d20d5e6b0466a3649b9fbe36231f90b20e5594109af52`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1305.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **91.79** | 78.6 / 90.4 / 109.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 79.85 | **91.29** | 79.1 / 90.0 / 107.6 | +0.0 MW | +0.0 MW |
| **SA1** | -47.31 | **-48.21** | -59.6 / -47.5 / -39.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-30.76** | -55.0 / -28.6 / -12.8 | +0.0 MW | -100.0 MW |
| **VIC1** | -44.23 | **-44.88** | -60.1 / -44.8 / -29.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2507` (`v3`: 825 · `v4`: 1516 · `v5`: 166)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,582.93` vs AEMO Baseline `A$967,275.34` (**+211,307.59**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,310.16` vs AEMO Baseline `A$948,615.51` (**+211,694.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,373.26` vs AEMO Baseline `A$35,236.18` (**-4,862.93**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,179,983.99` (`216.9 MWh`) vs AEMO Baseline `A$963,935.13` (`225.3 MWh`) (**+216,048.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.29 | 11.24 | -31.0% |
| QLD1 | 14.31 | 10.51 | -26.6% |
| SA1 | 42.64 | 35.89 | -15.8% |
| TAS1 | 15.51 | 12.02 | -22.5% |
| VIC1 | 15.74 | 12.67 | -19.5% |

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
