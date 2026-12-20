# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T04:00:00+11:00`
- **Published (Sydney):** `2026-12-21T03:52:52.940309+11:00` (**`+128s`** before interval start)
- **SHA-256 Digest:** `38a33e6d18180718434caf5081ed89ba27e9c0ab54bb7ba33cf97ba5a22dbf6f`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-0400.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 97.00 | **90.16** | 80.7 / 90.4 / 99.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.51 | **80.18** | 72.6 / 80.0 / 88.2 | +0.0 MW | +0.0 MW |
| **SA1** | 95.00 | **94.02** | 85.2 / 93.8 / 103.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 92.52 | **90.41** | 84.2 / 90.5 / 96.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.13 | **89.03** | 81.6 / 89.1 / 96.0 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 03:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3236` (`v3`: 825 · `v4`: 1516 · `v5`: 895)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,361,987.21` vs AEMO Baseline `A$1,104,492.05` (**+257,495.16**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,338,841.62` vs AEMO Baseline `A$1,081,416.17` (**+257,425.45**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,432.44` vs AEMO Baseline `A$42,205.25` (**-5,772.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,367,648.98` (`419.0 MWh`) vs AEMO Baseline `A$1,130,666.94` (`584.4 MWh`) (**+236,982.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.90 | 10.63 | -28.6% |
| QLD1 | 12.79 | 9.52 | -25.6% |
| SA1 | 35.05 | 29.49 | -15.9% |
| TAS1 | 15.00 | 11.71 | -22.0% |
| VIC1 | 16.01 | 12.33 | -23.0% |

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
