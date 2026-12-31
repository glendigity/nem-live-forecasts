# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T12:35:00+11:00`
- **Published (Sydney):** `2026-12-31T12:28:32.727886+11:00` (**`+88s`** before interval start)
- **SHA-256 Digest:** `59c286834502fe4944c38d1636b4b2806010dd65c9a34876c33482fb8f256e00`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.16 | **89.10** | 77.9 / 88.1 / 103.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **55.01** | 42.2 / 55.0 / 68.0 | +100.0 MW | -100.0 MW |
| **SA1** | -15.45 | **-17.29** | -25.0 / -16.8 / -11.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.05 | **21.96** | -11.5 / 23.2 / 53.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **4.78** | -5.0 / 3.9 / 17.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6066` (`v3`: 825 · `v4`: 1516 · `v5`: 3725)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,413,853.03` vs AEMO Baseline `A$2,022,816.79` (**+391,036.24**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,368,546.82` vs AEMO Baseline `A$1,980,536.08` (**+388,010.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,121.37` vs AEMO Baseline `A$69,932.50` (**-8,811.12**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,439,496.76` (`529.3 MWh`) vs AEMO Baseline `A$2,042,861.75` (`281.6 MWh`) (**+396,635.01**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.00 | 9.23 | -23.1% |
| QLD1 | 10.93 | 8.12 | -25.7% |
| SA1 | 26.75 | 21.63 | -19.2% |
| TAS1 | 19.78 | 13.66 | -30.9% |
| VIC1 | 23.03 | 16.55 | -28.2% |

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
