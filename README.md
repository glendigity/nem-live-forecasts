# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T23:50:00+11:00`
- **Published (Sydney):** `2027-01-02T23:42:08.924049+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `7e10aabe02642b8aea8dd8073406165c04626151f36b99d7d505be53b8fadaa7`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-2350.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 94.77 | **89.86** | 82.8 / 90.1 / 96.4 | +100.0 MW | +0.0 MW |
| **QLD1** | 79.11 | **80.06** | 74.1 / 80.0 / 86.2 | +0.0 MW | +0.0 MW |
| **SA1** | 88.44 | **88.38** | 79.0 / 88.1 / 98.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 85.07 | **84.45** | 78.3 / 84.5 / 90.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 88.35 | **86.51** | 78.8 / 86.5 / 94.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 23:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6707` (`v3`: 825 · `v4`: 1516 · `v5`: 4366)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,642,474.62` vs AEMO Baseline `A$2,149,663.63` (**+492,810.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,592,616.96` vs AEMO Baseline `A$2,103,641.62` (**+488,975.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,889.99` vs AEMO Baseline `A$75,119.12` (**-9,229.13**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,176.63` (`766.1 MWh`) vs AEMO Baseline `A$2,206,132.35` (`833.0 MWh`) (**+475,044.28**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.47 | 8.89 | -22.5% |
| QLD1 | 10.50 | 7.83 | -25.4% |
| SA1 | 26.06 | 21.32 | -18.2% |
| TAS1 | 18.90 | 13.22 | -30.1% |
| VIC1 | 21.79 | 15.52 | -28.8% |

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
