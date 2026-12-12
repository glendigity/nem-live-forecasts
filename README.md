# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-13T05:20:00+11:00`
- **Published (Sydney):** `2026-12-13T05:12:07.801120+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `aae9f0c4bb4b84b97ab53df921e7a5f13619b95b118df719c78181aaa6e3f1a2`
- **DigiCert Timestamp Proof:** `receipts/20261213/seal-20261213-0520.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 166.29 | **158.78** | 145.4 / 159.3 / 171.0 | +100.0 MW | +0.0 MW |
| **QLD1** | 149.80 | **156.06** | 144.9 / 155.6 / 168.4 | +0.0 MW | +0.0 MW |
| **SA1** | 146.51 | **149.84** | 137.4 / 149.7 / 162.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 138.72 | **135.72** | 124.4 / 136.2 / 145.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 152.53 | **149.20** | 136.7 / 149.7 / 160.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-13 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1338` (`v3`: 825 · `v4`: 513)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$568,079.13` vs AEMO Baseline `A$459,204.72` (**+108,874.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$557,511.43` vs AEMO Baseline `A$449,107.48` (**+108,403.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$14,069.04` vs AEMO Baseline `A$15,513.30` (**-1,444.26**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$513,975.22` (`150.7 MWh`) vs AEMO Baseline `A$405,805.82` (`143.1 MWh`) (**+108,169.40**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.18 | 11.66 | -17.7% |
| QLD1 | 14.97 | 11.19 | -25.3% |
| SA1 | 28.25 | 20.32 | -28.1% |
| TAS1 | 14.45 | 12.38 | -14.3% |
| VIC1 | 18.34 | 14.43 | -21.3% |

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
