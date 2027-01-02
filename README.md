# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T17:50:00+11:00`
- **Published (Sydney):** `2027-01-02T17:42:26.612826+11:00` (**`+154s`** before interval start)
- **SHA-256 Digest:** `cedc6c6740d628e97016772464587bb6df0fa358c7ec07859c663dc0449be4ca`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1750.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 25.11 | **45.77** | 25.1 / 45.6 / 67.0 | +0.0 MW | -100.0 MW |
| **QLD1** | 23.36 | **50.54** | 24.0 / 50.2 / 78.5 | +0.0 MW | -100.0 MW |
| **SA1** | -6.00 | **-2.31** | -10.6 / -2.9 / 7.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -15.01 | **-17.80** | -30.2 / -17.5 / -6.2 | +0.0 MW | +0.0 MW |
| **VIC1** | -44.27 | **-18.70** | -40.5 / -19.7 / 6.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 17:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6638` (`v3`: 825 · `v4`: 1516 · `v5`: 4297)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,628,587.41` vs AEMO Baseline `A$2,147,501.15` (**+481,086.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,578,997.88` vs AEMO Baseline `A$2,101,645.80` (**+477,352.08**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,652.41` vs AEMO Baseline `A$74,880.90` (**-9,228.49**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,644,650.29` (`953.7 MWh`) vs AEMO Baseline `A$2,176,526.70` (`846.5 MWh`) (**+468,123.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.92 | -22.5% |
| QLD1 | 10.50 | 7.84 | -25.3% |
| SA1 | 26.26 | 21.50 | -18.1% |
| TAS1 | 19.01 | 13.28 | -30.1% |
| VIC1 | 21.94 | 15.63 | -28.7% |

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
