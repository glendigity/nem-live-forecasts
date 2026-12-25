# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T02:10:00+11:00`
- **Published (Sydney):** `2026-12-26T02:02:10.377073+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `51f7c3075b31a471441cd251b0311ca7c6b3f7cdafdd5ddecd9fec5292b31764`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0210.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.02 | **77.66** | 70.8 / 77.8 / 84.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.83 | **79.42** | 72.5 / 79.2 / 86.8 | +0.0 MW | +0.0 MW |
| **SA1** | 28.70 | **27.73** | 20.9 / 27.6 / 35.0 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.06 | **-11.89** | -26.7 / -11.8 / 4.5 | -100.0 MW | +100.0 MW |
| **VIC1** | -0.56 | **-3.06** | -7.2 / -2.9 / 0.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4601` (`v3`: 825 · `v4`: 1516 · `v5`: 2260)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,908,623.27` vs AEMO Baseline `A$1,599,680.99` (**+308,942.28**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,875,402.85` vs AEMO Baseline `A$1,567,463.84` (**+307,939.01**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,041.08` vs AEMO Baseline `A$54,167.48` (**-6,126.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,937,620.18` (`859.9 MWh`) vs AEMO Baseline `A$1,629,421.65` (`754.1 MWh`) (**+308,198.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.03 | 9.73 | -25.3% |
| QLD1 | 11.04 | 8.24 | -25.4% |
| SA1 | 30.17 | 25.04 | -17.0% |
| TAS1 | 19.18 | 13.63 | -28.9% |
| VIC1 | 24.38 | 17.45 | -28.4% |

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
