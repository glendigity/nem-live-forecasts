# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T20:10:00+11:00`
- **Published (Sydney):** `2026-12-20T20:02:52.356492+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `259ba93cb69d79a68e20baae63fa80c6daabeafc2e1126f24fcc3a9393abc4b6`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2010.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.46 | **90.52** | 82.4 / 90.9 / 97.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 85.59 | **87.47** | 80.7 / 87.3 / 94.6 | +100.0 MW | +0.0 MW |
| **SA1** | 148.69 | **128.66** | 110.5 / 129.5 / 144.1 | +0.0 MW | +100.0 MW |
| **TAS1** | 120.28 | **114.06** | 103.2 / 114.6 / 123.1 | +0.0 MW | +100.0 MW |
| **VIC1** | 128.98 | **115.21** | 102.6 / 115.9 / 125.8 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 19:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3143` (`v3`: 825 · `v4`: 1516 · `v5`: 802)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,321,414.22` vs AEMO Baseline `A$1,083,455.37` (**+237,958.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,298,683.85` vs AEMO Baseline `A$1,060,562.82` (**+238,121.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$35,836.01` vs AEMO Baseline `A$41,011.12` (**-5,175.11**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,366,985.72` (`835.9 MWh`) vs AEMO Baseline `A$1,129,495.16` (`783.3 MWh`) (**+237,490.56**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.12 | 10.82 | -28.4% |
| QLD1 | 13.06 | 9.70 | -25.7% |
| SA1 | 35.80 | 30.14 | -15.8% |
| TAS1 | 15.27 | 11.88 | -22.2% |
| VIC1 | 16.30 | 12.52 | -23.2% |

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
