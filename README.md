# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T11:30:00+11:00`
- **Published (Sydney):** `2026-12-19T11:22:13.353506+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `bc6e378ba6bec9a5087e3cfcdbc211713e7defbf7556093f40e1877fa8a19546`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1130.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.40 | **133.21** | 107.0 / 132.1 / 161.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 83.09 | **77.15** | 67.1 / 77.4 / 86.3 | +0.0 MW | +0.0 MW |
| **SA1** | -85.02 | **-58.97** | -88.9 / -59.0 / -29.8 | +0.0 MW | -100.0 MW |
| **TAS1** | -41.33 | **-64.22** | -90.8 / -63.1 / -40.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -38.92 | **-63.80** | -82.3 / -63.1 / -47.1 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2768` (`v3`: 825 · `v4`: 1516 · `v5`: 427)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,246,465.35` vs AEMO Baseline `A$1,025,190.26` (**+221,275.09**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,226,513.23` vs AEMO Baseline `A$1,004,955.14` (**+221,558.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$31,987.83` vs AEMO Baseline `A$36,920.85` (**-4,933.02**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,250,212.49` (`164.5 MWh`) vs AEMO Baseline `A$1,031,434.52` (`139.2 MWh`) (**+218,777.97**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.11 | 11.25 | -30.2% |
| QLD1 | 14.01 | 10.26 | -26.8% |
| SA1 | 39.42 | 33.20 | -15.8% |
| TAS1 | 15.13 | 11.98 | -20.9% |
| VIC1 | 15.51 | 12.65 | -18.4% |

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
