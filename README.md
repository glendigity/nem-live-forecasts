# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T02:35:00+11:00`
- **Published (Sydney):** `2026-12-20T02:27:10.091014+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `5b41ed579b6a7c7798ca020fc2fb950e1b849af16a592a1c4e772e99f05667d7`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-0235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.93 | **77.15** | 70.0 / 77.7 / 82.8 | +100.0 MW | +0.0 MW |
| **QLD1** | 71.35 | **70.66** | 65.1 / 70.7 / 75.8 | +0.0 MW | +0.0 MW |
| **SA1** | 68.92 | **65.19** | 56.7 / 65.6 / 72.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 77.86 | **72.13** | 63.6 / 73.0 / 77.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 73.77 | **68.06** | 59.4 / 68.7 / 74.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2943` (`v3`: 825 · `v4`: 1516 · `v5`: 602)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,293,802.32` vs AEMO Baseline `A$1,052,960.27` (**+240,842.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,272,592.01` vs AEMO Baseline `A$1,031,561.88` (**+241,030.13**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,041.23` vs AEMO Baseline `A$38,088.76` (**-5,047.53**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,293,474.96` (`305.3 MWh`) vs AEMO Baseline `A$1,076,182.81` (`609.7 MWh`) (**+217,292.15**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.63 | 11.05 | -29.3% |
| QLD1 | 13.51 | 9.98 | -26.1% |
| SA1 | 37.59 | 31.68 | -15.7% |
| TAS1 | 14.79 | 11.76 | -20.5% |
| VIC1 | 15.24 | 12.42 | -18.5% |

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
