# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T16:05:00+11:00`
- **Published (Sydney):** `2026-12-24T15:57:19.541620+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `fd467c7cce7d26ec28dd9203bde45389d7a3502e8bb6f4bf04bbd7293ae91269`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-1605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 55.17 | **71.69** | 57.4 / 70.1 / 91.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 50.34 | **63.91** | 51.0 / 61.5 / 84.5 | +0.0 MW | -100.0 MW |
| **SA1** | -15.45 | **-17.56** | -26.4 / -16.6 / -12.4 | +0.0 MW | -100.0 MW |
| **TAS1** | -37.38 | **-35.27** | -44.8 / -35.8 / -23.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.89 | **-35.91** | -45.4 / -35.3 / -28.3 | -100.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4209` (`v3`: 825 · `v4`: 1516 · `v5`: 1868)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,860,535.24` vs AEMO Baseline `A$1,569,466.48` (**+291,068.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,829,102.34` vs AEMO Baseline `A$1,538,825.79` (**+290,276.54**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,950.47` vs AEMO Baseline `A$52,089.02` (**-6,138.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,883,425.29` (`733.5 MWh`) vs AEMO Baseline `A$1,584,895.76` (`385.1 MWh`) (**+298,529.53**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.94 | -26.2% |
| QLD1 | 11.56 | 8.60 | -25.6% |
| SA1 | 32.47 | 26.87 | -17.2% |
| TAS1 | 19.40 | 13.70 | -29.4% |
| VIC1 | 25.20 | 18.08 | -28.2% |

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
