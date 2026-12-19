# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T00:35:00+11:00`
- **Published (Sydney):** `2026-12-20T00:27:12.469453+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `a6af5332a8e16b11ab6f8b41e206ed325fc3ae95c3047eab1d5c017263c7432e`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **87.18** | 75.7 / 88.3 / 95.6 | +0.0 MW | +100.0 MW |
| **QLD1** | 85.77 | **80.62** | 73.1 / 81.2 / 86.4 | +0.0 MW | +0.0 MW |
| **SA1** | 75.81 | **71.74** | 60.1 / 72.7 / 79.8 | +100.0 MW | +0.0 MW |
| **TAS1** | 73.20 | **71.41** | 65.3 / 71.8 / 76.0 | +100.0 MW | +100.0 MW |
| **VIC1** | 15.50 | **58.04** | 27.3 / 58.5 / 85.3 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2919` (`v3`: 825 · `v4`: 1516 · `v5`: 578)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,276,687.75` vs AEMO Baseline `A$1,037,650.76` (**+239,036.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,255,743.69` vs AEMO Baseline `A$1,016,502.37` (**+239,241.32**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,001.06` vs AEMO Baseline `A$37,978.54` (**-4,977.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,144.55` (`594.1 MWh`) vs AEMO Baseline `A$1,076,996.51` (`847.4 MWh`) (**+216,148.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.71 | 11.11 | -29.3% |
| QLD1 | 13.60 | 10.04 | -26.2% |
| SA1 | 37.85 | 31.90 | -15.7% |
| TAS1 | 14.84 | 11.79 | -20.6% |
| VIC1 | 15.18 | 12.41 | -18.2% |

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
