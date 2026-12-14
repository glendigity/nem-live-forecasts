# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-14T23:10:00+11:00`
- **Published (Sydney):** `2026-12-14T23:02:11.364488+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `529739eed0007260897ec121854692079d44657ae9f47de2435d9437a438e149`
- **DigiCert Timestamp Proof:** `receipts/20261214/seal-20261214-2310.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 130.27 | **130.39** | 121.4 / 130.3 / 139.9 | +0.0 MW | +100.0 MW |
| **QLD1** | 110.13 | **116.10** | 108.9 / 115.7 / 124.4 | +0.0 MW | +0.0 MW |
| **SA1** | 111.35 | **115.96** | 107.3 / 115.5 / 126.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 89.66 | **92.86** | 86.9 / 92.5 / 100.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 100.23 | **102.88** | 95.7 / 102.6 / 110.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-14 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1823` (`v3`: 825 · `v4`: 998)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$618,124.58` vs AEMO Baseline `A$437,764.18` (**+180,360.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$604,160.10` vs AEMO Baseline `A$423,758.22` (**+180,401.88**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$21,417.84` vs AEMO Baseline `A$23,254.99` (**-1,837.15**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$645,045.95` (`677.9 MWh`) vs AEMO Baseline `A$481,966.00` (`829.6 MWh`) (**+163,079.95**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.59 | 11.99 | -31.8% |
| QLD1 | 14.72 | 10.81 | -26.6% |
| SA1 | 26.87 | 18.96 | -29.4% |
| TAS1 | 14.69 | 11.91 | -18.9% |
| VIC1 | 16.84 | 13.22 | -21.5% |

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
