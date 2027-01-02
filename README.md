# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-03T01:50:00+11:00`
- **Published (Sydney):** `2027-01-03T01:42:08.668278+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `16b0388c15642be4c04b43dbbc8a305e16143ad9f07c464e9e91965898026f15`
- **DigiCert Timestamp Proof:** `receipts/20270103/seal-20270103-0150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 103.51 | **94.54** | 83.7 / 95.2 / 103.7 | +100.0 MW | +0.0 MW |
| **QLD1** | 75.83 | **77.09** | 69.1 / 77.1 / 85.0 | +0.0 MW | +0.0 MW |
| **SA1** | 105.00 | **98.57** | 87.7 / 98.7 / 108.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.15 | **83.54** | 77.5 / 83.6 / 89.1 | +0.0 MW | +0.0 MW |
| **VIC1** | 106.39 | **99.22** | 89.4 / 99.5 / 108.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-03 01:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6730` (`v3`: 825 · `v4`: 1516 · `v5`: 4389)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,649,274.12` vs AEMO Baseline `A$2,150,382.04` (**+498,892.08**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,599,333.12` vs AEMO Baseline `A$2,104,351.70` (**+494,981.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,945.37` vs AEMO Baseline `A$75,175.52` (**-9,230.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,682,575.53` (`675.7 MWh`) vs AEMO Baseline `A$2,209,366.88` (`824.0 MWh`) (**+473,208.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.46 | 8.88 | -22.5% |
| QLD1 | 10.48 | 7.82 | -25.4% |
| SA1 | 25.99 | 21.27 | -18.2% |
| TAS1 | 18.84 | 13.18 | -30.1% |
| VIC1 | 21.73 | 15.48 | -28.8% |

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
