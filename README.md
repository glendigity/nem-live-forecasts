# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T02:40:00+11:00`
- **Published (Sydney):** `2027-01-02T02:32:11.572595+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `c083abf98d34037cc2d6738977662076c197c66292d605db732c224db4dcc815`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0240.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.20 | **63.08** | 56.5 / 63.3 / 69.2 | +0.0 MW | +0.0 MW |
| **QLD1** | 57.38 | **58.48** | 53.0 / 58.4 / 64.1 | +0.0 MW | +0.0 MW |
| **SA1** | 79.30 | **75.13** | 65.6 / 75.3 / 84.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 90.04 | **81.78** | 68.9 / 82.5 / 92.5 | +0.0 MW | +100.0 MW |
| **VIC1** | 95.00 | **85.92** | 73.2 / 86.3 / 97.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 02:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6480` (`v3`: 825 · `v4`: 1516 · `v5`: 4139)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,566,809.58` vs AEMO Baseline `A$2,105,341.64` (**+461,467.93**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,518,623.09` vs AEMO Baseline `A$2,060,638.31` (**+457,984.78**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,988.47` vs AEMO Baseline `A$72,796.80` (**-8,808.33**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,727.52` (`660.1 MWh`) vs AEMO Baseline `A$2,151,248.45` (`725.9 MWh`) (**+444,479.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.65 | 9.01 | -22.7% |
| QLD1 | 10.67 | 7.96 | -25.4% |
| SA1 | 26.27 | 21.25 | -19.1% |
| TAS1 | 19.09 | 13.35 | -30.1% |
| VIC1 | 22.24 | 15.86 | -28.7% |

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
