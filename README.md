# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-25T03:50:00+11:00`
- **Published (Sydney):** `2026-12-25T03:42:13.863737+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `408281149a68369490cee7df509d4b0a60cfc8b2e27505c1cf9c486066dca283`
- **DigiCert Timestamp Proof:** `receipts/20261225/seal-20261225-0350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **64.38** | 55.6 / 64.1 / 74.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 59.64 | **62.52** | 53.8 / 62.2 / 72.1 | +0.0 MW | +0.0 MW |
| **SA1** | 37.58 | **32.26** | 22.4 / 32.6 / 40.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 27.85 | **11.46** | -4.0 / 12.6 / 23.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 25.13 | **16.57** | 5.6 / 16.9 / 26.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-25 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4346` (`v3`: 825 · `v4`: 1516 · `v5`: 2005)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,886,621.60` vs AEMO Baseline `A$1,579,680.90` (**+306,940.71**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,854,466.87` vs AEMO Baseline `A$1,548,590.21` (**+305,876.65**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$46,526.97` vs AEMO Baseline `A$52,677.77` (**-6,150.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,896,077.20` (`512.8 MWh`) vs AEMO Baseline `A$1,595,721.74` (`601.8 MWh`) (**+300,355.46**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.24 | 9.78 | -26.1% |
| QLD1 | 11.43 | 8.48 | -25.8% |
| SA1 | 31.62 | 26.18 | -17.2% |
| TAS1 | 19.25 | 13.70 | -28.8% |
| VIC1 | 24.83 | 17.87 | -28.0% |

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
