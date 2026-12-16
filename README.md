# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-16T19:10:00+11:00`
- **Published (Sydney):** `2026-12-16T19:02:54.551216+11:00` (**`+126s`** before interval start)
- **SHA-256 Digest:** `77afdb47972c0890a83a5c7131eaa0b1b3ab8a009f6804b6925f507ae9727528`
- **DigiCert Timestamp Proof:** `receipts/20261216/seal-20261216-1910.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 152.16 | **152.17** | 138.7 / 151.7 / 167.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 152.81 | **168.26** | 154.0 / 166.5 / 188.5 | +0.0 MW | +0.0 MW |
| **SA1** | 148.72 | **199.30** | 165.4 / 194.7 / 247.4 | +0.0 MW | -100.0 MW |
| **TAS1** | 136.26 | **145.41** | 125.5 / 144.8 / 167.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 147.95 | **175.16** | 152.7 / 172.0 / 207.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-15 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2020` (`v3`: 825 · `v4`: 1195)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,064,731.50` vs AEMO Baseline `A$914,571.65` (**+150,159.85**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,049,366.61` vs AEMO Baseline `A$899,035.28` (**+150,331.33**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$24,189.93` vs AEMO Baseline `A$28,118.94` (**-3,929.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,074,697.73` (`646.8 MWh`) vs AEMO Baseline `A$907,696.46` (`356.8 MWh`) (**+167,001.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.55 | 11.45 | -30.9% |
| QLD1 | 13.94 | 10.29 | -26.2% |
| SA1 | 49.79 | 42.12 | -15.4% |
| TAS1 | 14.78 | 12.11 | -18.1% |
| VIC1 | 16.76 | 13.20 | -21.3% |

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
