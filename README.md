# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T05:25:00+11:00`
- **Published (Sydney):** `2026-12-31T05:17:12.042554+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `ea982095a39b79c934b22b88f44e013bf79809edf45f7278a036ed5592e9d152`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-0525.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 120.00 | **111.92** | 100.8 / 111.7 / 123.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 100.81 | **101.43** | 92.9 / 101.0 / 111.2 | +0.0 MW | +0.0 MW |
| **SA1** | 127.50 | **117.13** | 95.5 / 116.7 / 140.5 | +0.0 MW | +100.0 MW |
| **TAS1** | 116.39 | **104.10** | 87.3 / 104.5 / 119.8 | +0.0 MW | +100.0 MW |
| **VIC1** | 124.42 | **112.86** | 96.8 / 112.3 / 130.6 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5988` (`v3`: 825 · `v4`: 1516 · `v5`: 3647)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,393,835.10` vs AEMO Baseline `A$1,971,455.26` (**+422,379.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,349,397.39` vs AEMO Baseline `A$1,930,075.83` (**+419,321.56**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$60,503.48` vs AEMO Baseline `A$69,327.73` (**-8,824.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,398,632.66` (`382.9 MWh`) vs AEMO Baseline `A$2,005,968.55` (`556.8 MWh`) (**+392,664.11**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.06 | 9.27 | -23.2% |
| QLD1 | 11.00 | 8.17 | -25.7% |
| SA1 | 26.81 | 21.67 | -19.2% |
| TAS1 | 19.81 | 13.59 | -31.4% |
| VIC1 | 23.16 | 16.64 | -28.2% |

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
