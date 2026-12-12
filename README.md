# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T06:40:00+11:00`
- **Published (Sydney):** `2026-12-13T06:32:09.053618+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `1710b95b39374bce6645e1710572166f7ccd2efe8e5d11a1129f543f558e2e66`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0640.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.84 | **120.11** | 105.6 / 120.7 / 133.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 115.49 | **113.23** | 100.3 / 113.4 / 125.4 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **120.06** | 105.3 / 120.4 / 133.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 109.78 | **104.58** | 93.6 / 105.2 / 113.4 | +100.0 MW | +0.0 MW |
| **VIC1** | 119.94 | **116.15** | 101.4 / 116.7 / 129.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1349` (`v3`: 825 · `v4`: 524)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$583,827.99` vs AEMO Baseline `A$462,417.26` (**+121,410.73**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$573,155.06` vs AEMO Baseline `A$452,298.24` (**+120,856.82**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$14,578.39` vs AEMO Baseline `A$16,045.70` (**-1,467.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$520,737.62` (`36.6 MWh`) vs AEMO Baseline `A$413,610.01` (`119.4 MWh`) (**+107,127.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.12 | 11.62 | -17.7% |
| QLD1 | 14.91 | 11.15 | -25.2% |
| SA1 | 28.08 | 20.21 | -28.1% |
| TAS1 | 14.38 | 12.32 | -14.3% |
| VIC1 | 18.24 | 14.36 | -21.3% |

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
