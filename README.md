# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T22:40:00+11:00`
- **Published (Sydney):** `2026-12-13T22:32:11.396342+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `865dd3900b45207bddd94c30e303d62e201fcce93a625e4d09cd79b274a1f796`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-2240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 165.94 | **157.43** | 142.0 / 157.6 / 172.6 | +100.0 MW | +100.0 MW |
| **QLD1** | 139.40 | **140.51** | 129.0 / 140.5 / 151.9 | +0.0 MW | +100.0 MW |
| **SA1** | 111.01 | **129.56** | 111.4 / 128.4 / 150.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 74.22 | **95.75** | 76.9 / 93.1 / 122.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 83.58 | **112.76** | 88.4 / 112.4 / 136.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1539` (`v3`: 825 · `v4`: 714)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$583,236.51` vs AEMO Baseline `A$454,193.04` (**+129,043.47**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$571,074.52` vs AEMO Baseline `A$442,346.54` (**+128,727.98**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$17,150.64` vs AEMO Baseline `A$18,884.35` (**-1,733.71**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$588,819.43` (`490.6 MWh`) vs AEMO Baseline `A$460,624.30` (`476.1 MWh`) (**+128,195.13**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.18 | 11.40 | -19.6% |
| QLD1 | 14.69 | 11.00 | -25.1% |
| SA1 | 28.59 | 19.97 | -30.1% |
| TAS1 | 14.15 | 12.17 | -14.0% |
| VIC1 | 17.90 | 14.04 | -21.6% |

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
