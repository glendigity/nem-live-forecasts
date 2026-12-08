# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-09T08:30:00+11:00`
- **Published (Sydney):** `2026-12-09T08:22:52.985583+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `ab0a7510be8fb8f44dd5caef303f5859f698b16ebb29d56187d928d0889553e3`
- **DigiCert Timestamp Proof:** `receipts/20261209/seal-20261209-0830.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.15 | **43.69** | 28.6 / 44.5 / 56.3 | +100.0 MW | +100.0 MW |
| **QLD1** | 49.75 | **34.58** | 17.4 / 35.3 / 50.1 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-6.81** | -12.5 / -6.8 / -1.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.18 | **68.60** | 56.6 / 69.7 / 76.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -8.01 | **-10.24** | -17.8 / -10.1 / -3.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (`nem-pricepredict-seal-v3`, Real AEMO 10-Band NEMDE Clearing)

- **Last updated (Sydney):** `2026-12-09 08:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v3` (`NEM PricePredict v2 Unified`, `aemo-10band-nemde`)
- **Settled pre-outcome intervals (`nem-pricepredict-seal-v3`):** `242`
- **Cumulative Gross Cashflow:** NEM PricePredict `A$77,619.13` vs AEMO Baseline `A$48,973.71` (**+28,645.42**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$75,482.35` vs AEMO Baseline `A$47,264.44` (**+28,217.91**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$2,116.15` vs AEMO Baseline `A$2,435.32` (**-319.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$60,289.96` (`125.7 MWh`) vs AEMO Baseline `A$49,951.03` (`399.6 MWh`) (**+10,338.93**)
- **Archived prior-schema (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 10.01 | 8.78 | -12.3% |
| QLD1 | 7.90 | 6.69 | -15.4% |
| SA1 | 8.83 | 6.42 | -27.2% |
| TAS1 | 17.12 | 11.64 | -32.0% |
| VIC1 | 16.50 | 10.97 | -33.5% |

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
