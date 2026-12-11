# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-11T22:45:00+11:00`
- **Published (Sydney):** `2026-12-11T22:37:08.742974+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `a617e28e4cb2244570be11d665d0dfcd88c608fe4a484f81144137b2cf5fc160`
- **DigiCert Timestamp Proof:** `receipts/20261211/seal-20261211-2245.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 210.00 | **198.04** | 169.0 / 197.3 / 229.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 185.60 | **192.37** | 167.0 / 191.4 / 219.7 | +0.0 MW | +100.0 MW |
| **SA1** | 128.01 | **140.35** | 124.5 / 138.6 / 161.1 | +100.0 MW | +0.0 MW |
| **TAS1** | 75.06 | **81.89** | 72.0 / 80.9 / 94.7 | +0.0 MW | +0.0 MW |
| **VIC1** | 79.51 | **88.71** | 75.2 / 87.7 / 104.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-11 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `989` (`v3`: 825 · `v4`: 164)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$381,663.84` vs AEMO Baseline `A$273,379.89` (**+108,283.95**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$373,480.20` vs AEMO Baseline `A$265,659.24` (**+107,820.96**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$9,073.30` vs AEMO Baseline `A$9,884.79` (**-811.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$361,448.32` (`355.2 MWh`) vs AEMO Baseline `A$285,248.89` (`563.7 MWh`) (**+76,199.43**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.86 | 11.53 | -10.4% |
| QLD1 | 13.57 | 10.84 | -20.1% |
| SA1 | 25.22 | 17.03 | -32.5% |
| TAS1 | 13.16 | 10.29 | -21.8% |
| VIC1 | 17.23 | 12.83 | -25.5% |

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
