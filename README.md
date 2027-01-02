# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T21:25:00+11:00`
- **Published (Sydney):** `2027-01-02T21:17:10.223733+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `75739140e01695865ddd63837f1a2d4c45096ff609816fd98dc1ee3ac8fb6d0e`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-2125.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.50 | **80.19** | 70.2 / 80.1 / 90.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 68.00 | **74.03** | 65.0 / 73.5 / 84.8 | +0.0 MW | +0.0 MW |
| **SA1** | 98.00 | **92.45** | 81.6 / 93.0 / 101.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.08 | **83.89** | 78.2 / 84.1 / 88.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 92.91 | **88.16** | 79.7 / 88.5 / 95.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 21:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6677` (`v3`: 825 · `v4`: 1516 · `v5`: 4336)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,638,225.52` vs AEMO Baseline `A$2,149,009.19` (**+489,216.33**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,588,426.18` vs AEMO Baseline `A$2,102,995.51` (**+485,430.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,798.23` vs AEMO Baseline `A$75,029.78` (**-9,231.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,733.08` (`829.4 MWh`) vs AEMO Baseline `A$2,206,827.73` (`842.0 MWh`) (**+475,905.35**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.91 | -22.5% |
| QLD1 | 10.52 | 7.84 | -25.4% |
| SA1 | 26.16 | 21.40 | -18.2% |
| TAS1 | 18.97 | 13.27 | -30.1% |
| VIC1 | 21.87 | 15.58 | -28.8% |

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
