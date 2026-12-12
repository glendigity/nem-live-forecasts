# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-12T23:35:00+11:00`
- **Published (Sydney):** `2026-12-12T23:27:10.671862+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `6f14f65359fae6a68d4d189ce87321a28e3b1e6960bd1c1d02b5ab4f22da3369`
- **DigiCert Timestamp Proof:** `receipts/20261212/seal-20261212-2335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 310.54 | **303.14** | 272.7 / 303.0 / 334.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 272.72 | **288.08** | 262.6 / 286.4 / 318.2 | +0.0 MW | +0.0 MW |
| **SA1** | 266.40 | **276.39** | 253.0 / 275.2 / 303.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 250.44 | **216.58** | 119.8 / 219.7 / 307.6 | +0.0 MW | +0.0 MW |
| **VIC1** | 281.00 | **280.78** | 256.2 / 280.7 / 305.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-12 23:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v4` (`NEM PricePredict v4 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Settled pre-outcome 10-band intervals:** `1268` (`v3`: 825 · `v4`: 443)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$506,559.43` vs AEMO Baseline `A$421,589.73` (**+84,969.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$496,364.23` vs AEMO Baseline `A$411,906.66` (**+84,457.57**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$12,498.55` vs AEMO Baseline `A$14,001.95` (**-1,503.40**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$491,880.91` (`421.0 MWh`) vs AEMO Baseline `A$375,907.19` (`308.0 MWh`) (**+115,973.72**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.67 | 11.54 | -15.6% |
| QLD1 | 14.61 | 11.03 | -24.5% |
| SA1 | 28.80 | 20.66 | -28.2% |
| TAS1 | 14.30 | 12.16 | -15.0% |
| VIC1 | 18.35 | 14.47 | -21.2% |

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
