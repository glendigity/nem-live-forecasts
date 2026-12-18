# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T19:55:00+11:00`
- **Published (Sydney):** `2026-12-18T19:47:10.594915+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `b3d43ecab007ed644122476e6aa4e5337f06daadc12540a57806cb246ea3074e`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1955.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 105.67 | **98.66** | 88.1 / 99.3 / 107.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.46 | **100.09** | 91.3 / 100.3 / 108.0 | +0.0 MW | +0.0 MW |
| **SA1** | 44.82 | **62.10** | 40.2 / 62.0 / 84.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 12.27 | **49.34** | 15.6 / 50.6 / 78.7 | +100.0 MW | -100.0 MW |
| **VIC1** | 10.50 | **40.73** | 16.5 / 41.9 / 60.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2590` (`v3`: 825 · `v4`: 1516 · `v5`: 249)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,206,714.19` vs AEMO Baseline `A$971,029.16` (**+235,685.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,187,648.12` vs AEMO Baseline `A$951,711.99` (**+235,936.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,221.85` vs AEMO Baseline `A$36,106.57` (**-4,884.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,206,400.24` (`590.5 MWh`) vs AEMO Baseline `A$984,415.61` (`683.4 MWh`) (**+221,984.63**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.42 | 11.48 | -30.1% |
| QLD1 | 14.61 | 10.63 | -27.2% |
| SA1 | 41.35 | 34.85 | -15.7% |
| TAS1 | 15.50 | 12.11 | -21.9% |
| VIC1 | 15.49 | 12.57 | -18.8% |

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
