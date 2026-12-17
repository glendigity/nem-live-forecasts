# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T07:50:00+11:00`
- **Published (Sydney):** `2026-12-18T07:42:41.551030+11:00` (**`+139s`** before interval start)
- **SHA-256 Digest:** `226035d5d57237bc8270e2aed15f285cda6e35dbb310362e22a94957051ba025`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-0750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 96.20 | **96.05** | 84.1 / 95.6 / 109.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 89.47 | **89.87** | 79.5 / 89.5 / 101.4 | +0.0 MW | +0.0 MW |
| **SA1** | 138.00 | **40.60** | -15.1 / 32.9 / 130.2 | +0.0 MW | +100.0 MW |
| **TAS1** | -7.31 | **-10.10** | -17.8 / -9.5 / -4.9 | +0.0 MW | +0.0 MW |
| **VIC1** | -16.43 | **-12.79** | -21.7 / -13.2 / -2.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 07:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2451` (`v3`: 825 · `v4`: 1516 · `v5`: 110)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,178,997.90` vs AEMO Baseline `A$952,216.26` (**+226,781.64**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,160,989.94` vs AEMO Baseline `A$933,921.02` (**+227,068.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$29,885.96` vs AEMO Baseline `A$34,743.29` (**-4,857.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,175,090.27` (`102.8 MWh`) vs AEMO Baseline `A$957,819.95` (`236.2 MWh`) (**+217,270.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.55 | 11.32 | -31.6% |
| QLD1 | 14.44 | 10.60 | -26.6% |
| SA1 | 43.23 | 36.36 | -15.9% |
| TAS1 | 15.69 | 12.10 | -22.9% |
| VIC1 | 15.90 | 12.79 | -19.6% |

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
