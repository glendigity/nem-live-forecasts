# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T17:45:00+11:00`
- **Published (Sydney):** `2027-01-02T17:38:13.282429+11:00` (**`+107s`** before interval start)
- **SHA-256 Digest:** `df3146571115189bb7c39972f596b5c8b855ec1122a1cb7711cc72c7d5b9f74f`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1745.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -1.34 | **23.29** | 3.5 / 22.2 / 46.4 | +0.0 MW | -100.0 MW |
| **QLD1** | -1.32 | **27.57** | 3.5 / 25.4 / 58.3 | -100.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-6.45** | -13.0 / -6.7 / 0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -15.01 | **-9.42** | -20.3 / -11.5 / 8.8 | +0.0 MW | +0.0 MW |
| **VIC1** | -19.99 | **-15.72** | -22.6 / -16.2 / -7.2 | +0.0 MW | +0.0 MW |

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
