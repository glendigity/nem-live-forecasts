# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T13:25:00+11:00`
- **Published (Sydney):** `2026-12-18T13:17:47.310853+11:00` (**`+133s`** before interval start)
- **SHA-256 Digest:** `13f7b8437b4802799a4c68423fc61fa026636b61de96b2f166bdbbafefa45668`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1325.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.10 | **92.06** | 79.5 / 90.8 / 108.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **94.80** | 85.4 / 94.4 / 105.4 | +0.0 MW | +0.0 MW |
| **SA1** | -36.00 | **-42.97** | -59.3 / -40.7 / -34.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -6.27 | **-11.48** | -23.8 / -10.9 / -1.1 | +0.0 MW | -100.0 MW |
| **VIC1** | -44.23 | **-47.99** | -66.1 / -47.1 / -32.6 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 13:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2512` (`v3`: 825 · `v4`: 1516 · `v5`: 171)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,179,601.59` vs AEMO Baseline `A$970,558.84` (**+209,042.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,161,312.16` vs AEMO Baseline `A$951,832.34` (**+209,479.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,425.50` vs AEMO Baseline `A$35,286.74` (**-4,861.25**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,853.90` (`232.3 MWh`) vs AEMO Baseline `A$968,581.81` (`286.8 MWh`) (**+213,272.09**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.28 | 11.23 | -31.0% |
| QLD1 | 14.31 | 10.50 | -26.6% |
| SA1 | 42.57 | 35.83 | -15.8% |
| TAS1 | 15.53 | 12.03 | -22.5% |
| VIC1 | 15.73 | 12.67 | -19.4% |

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
