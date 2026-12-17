# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-17T13:00:00+11:00`
- **Published (Sydney):** `2026-12-17T12:52:11.106165+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `ff48a088056ed285965708d80761d5d7eb0b3a70aced340cb77a4e2711bdfdb8`
- **DigiCert Timestamp Proof:** `receipts/20261217/seal-20261217-1300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 64.05 | **81.08** | 63.4 / 80.5 / 100.7 | +0.0 MW | -100.0 MW |
| **QLD1** | 57.33 | **78.55** | 59.3 / 77.1 / 102.4 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-7.03** | -16.4 / -5.9 / -1.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.03 | **65.03** | 33.6 / 69.9 / 80.4 | +100.0 MW | +0.0 MW |
| **VIC1** | -20.00 | **-20.68** | -31.1 / -19.5 / -14.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-17 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `2229` (`v3`: 825 · `v4`: 1404)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,139,735.56` vs AEMO Baseline `A$936,242.71` (**+203,492.84**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,123,145.63` vs AEMO Baseline `A$919,248.94` (**+203,896.69**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$28,343.92` vs AEMO Baseline `A$33,101.81` (**-4,757.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,128,401.91` (`204.3 MWh`) vs AEMO Baseline `A$929,263.11` (`290.4 MWh`) (**+199,138.80**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.19 | 11.19 | -30.9% |
| QLD1 | 13.88 | 10.22 | -26.4% |
| SA1 | 46.66 | 39.33 | -15.7% |
| TAS1 | 14.68 | 12.25 | -16.6% |
| VIC1 | 16.34 | 13.12 | -19.7% |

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
