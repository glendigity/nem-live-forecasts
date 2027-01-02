# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T17:05:00+11:00`
- **Published (Sydney):** `2027-01-02T16:57:15.191831+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `c12c6762e396371067e38fd7bfb02bcf5fc4f6cb58a1e86d8ec242ad3f544db9`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1705.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 21.41 | **31.72** | 21.8 / 30.3 / 46.2 | +0.0 MW | -100.0 MW |
| **QLD1** | 19.29 | **34.27** | 21.5 / 31.8 / 55.0 | +0.0 MW | -100.0 MW |
| **SA1** | -236.00 | **-213.44** | -319.6 / -207.5 / -119.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.04 | **-6.99** | -45.0 / -5.8 / 31.1 | +0.0 MW | +0.0 MW |
| **VIC1** | -50.11 | **-35.52** | -51.9 / -36.4 / -16.5 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6633` (`v3`: 825 · `v4`: 1516 · `v5`: 4292)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,627,352.34` vs AEMO Baseline `A$2,147,300.45` (**+480,051.89**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,577,849.58` vs AEMO Baseline `A$2,101,495.11` (**+476,354.47**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,622.28` vs AEMO Baseline `A$74,844.18` (**-9,221.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,648,118.56` (`873.7 MWh`) vs AEMO Baseline `A$2,176,378.36` (`800.5 MWh`) (**+471,740.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.50 | 8.91 | -22.6% |
| QLD1 | 10.49 | 7.83 | -25.4% |
| SA1 | 26.23 | 21.46 | -18.2% |
| TAS1 | 18.99 | 13.27 | -30.1% |
| VIC1 | 21.95 | 15.64 | -28.8% |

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
