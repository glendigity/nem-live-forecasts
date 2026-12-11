# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T22:20:00+11:00`
- **Published (Sydney):** `2026-12-11T22:12:41.444143+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `845a8f0b70aa13bfc2a16549ba33a354f3f96259eb8e2123369d8abdc4899f34`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 230.02 | **207.23** | 171.9 / 207.5 / 241.5 | +0.0 MW | +100.0 MW |
| **QLD1** | 204.59 | **206.14** | 174.6 / 206.0 / 236.6 | +0.0 MW | +0.0 MW |
| **SA1** | 136.37 | **159.53** | 134.2 / 157.4 / 190.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 75.29 | **101.74** | 80.6 / 99.2 / 129.5 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.51 | **114.21** | 88.1 / 112.3 / 143.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `983` (`v3`: 825 · `v4`: 158)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$377,769.43` vs AEMO Baseline `A$267,270.16` (**+110,499.26**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$369,610.79` vs AEMO Baseline `A$259,591.18` (**+110,019.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$8,961.17` vs AEMO Baseline `A$9,772.08` (**-810.92**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$361,044.55` (`382.3 MWh`) vs AEMO Baseline `A$283,516.35` (`608.9 MWh`) (**+77,528.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.82 | 11.48 | -10.5% |
| QLD1 | 13.56 | 10.82 | -20.3% |
| SA1 | 25.25 | 17.05 | -32.5% |
| TAS1 | 13.03 | 10.25 | -21.3% |
| VIC1 | 17.09 | 12.80 | -25.1% |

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
