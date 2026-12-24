# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T02:55:00+11:00`
- **Published (Sydney):** `2026-12-25T02:47:11.204047+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `f776b6f127b810766ef7ebf313d14bd88e65b9b1889ceff798f132943b929de3`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **65.32** | 59.6 / 65.1 / 71.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 60.40 | **62.90** | 57.5 / 62.6 / 69.1 | +0.0 MW | +0.0 MW |
| **SA1** | 31.85 | **33.43** | 25.2 / 33.2 / 42.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 16.57 | **14.66** | 5.3 / 14.5 / 24.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 15.50 | **18.47** | 9.2 / 17.6 / 30.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4335` (`v3`: 825 · `v4`: 1516 · `v5`: 1994)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,646.60` vs AEMO Baseline `A$1,579,680.90` (**+306,965.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,508.53` vs AEMO Baseline `A$1,548,590.21` (**+305,918.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,488.04` vs AEMO Baseline `A$52,639.92` (**-6,151.88**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,895,527.40` (`514.1 MWh`) vs AEMO Baseline `A$1,594,729.90` (`601.8 MWh`) (**+300,797.50**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.26 | 9.80 | -26.1% |
| QLD1 | 11.45 | 8.50 | -25.8% |
| SA1 | 31.68 | 26.23 | -17.2% |
| TAS1 | 19.26 | 13.71 | -28.8% |
| VIC1 | 24.86 | 17.89 | -28.0% |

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
