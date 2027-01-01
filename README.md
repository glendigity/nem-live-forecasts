# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T06:10:00+11:00`
- **Published (Sydney):** `2027-01-02T06:02:08.840403+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `be13afa1d29fd9c5bec35ac6859a665b1b43aa6ae63e8e08569b309ffa411d03`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **60.66** | 46.5 / 61.5 / 72.9 | +100.0 MW | +100.0 MW |
| **QLD1** | 65.48 | **49.33** | 35.6 / 50.1 / 61.3 | +0.0 MW | +0.0 MW |
| **SA1** | 82.16 | **78.42** | 66.8 / 78.8 / 88.8 | +100.0 MW | +100.0 MW |
| **TAS1** | 92.06 | **90.82** | 77.3 / 91.1 / 103.7 | +100.0 MW | +0.0 MW |
| **VIC1** | 94.35 | **92.98** | 82.6 / 92.8 / 103.9 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 06:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6521` (`v3`: 825 · `v4`: 1516 · `v5`: 4180)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,584,215.80` vs AEMO Baseline `A$2,116,403.04` (**+467,812.76**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,535,779.32` vs AEMO Baseline `A$2,071,541.38` (**+464,237.94**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,867.29` vs AEMO Baseline `A$73,855.24` (**-8,987.94**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,594,411.52` (`389.0 MWh`) vs AEMO Baseline `A$2,152,182.75` (`554.1 MWh`) (**+442,228.76**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.60 | 8.97 | -22.7% |
| QLD1 | 10.62 | 7.92 | -25.4% |
| SA1 | 26.14 | 21.15 | -19.1% |
| TAS1 | 19.04 | 13.31 | -30.1% |
| VIC1 | 22.16 | 15.80 | -28.7% |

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
