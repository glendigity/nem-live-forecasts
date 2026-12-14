# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-15T06:45:00+11:00`
- **Published (Sydney):** `2026-12-15T06:37:10.231064+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `30b665d22017d2eb390e0b0c5e77df0e0810d0cae64bb9e2e0a95ce928a0c086`
- **DigiCert Timestamp Proof:** `receipts/20261215/seal-20261215-0645.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 128.32 | **128.48** | 117.0 / 128.7 / 139.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.10 | **110.99** | 101.3 / 111.0 / 120.6 | +0.0 MW | +100.0 MW |
| **SA1** | 183.46 | **154.23** | 119.9 / 154.9 / 186.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 147.37 | **128.69** | 104.6 / 130.7 / 146.8 | +100.0 MW | +100.0 MW |
| **VIC1** | 161.02 | **142.29** | 116.9 / 143.4 / 163.7 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 06:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1912` (`v3`: 825 · `v4`: 1087)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$639,078.41` vs AEMO Baseline `A$484,478.99` (**+154,599.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$624,930.60` vs AEMO Baseline `A$470,081.37` (**+154,849.23**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$23,120.79` vs AEMO Baseline `A$25,086.01` (**-1,965.22**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$646,337.05` (`479.1 MWh`) vs AEMO Baseline `A$483,570.19` (`404.7 MWh`) (**+162,766.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 17.15 | 11.70 | -31.8% |
| QLD1 | 14.22 | 10.52 | -26.0% |
| SA1 | 25.89 | 18.29 | -29.4% |
| TAS1 | 14.25 | 11.61 | -18.6% |
| VIC1 | 16.28 | 12.82 | -21.3% |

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
