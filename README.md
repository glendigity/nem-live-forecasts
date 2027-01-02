# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T20:35:00+11:00`
- **Published (Sydney):** `2027-01-02T20:27:10.956965+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `12a57d97ce9d07d857b4bdac87183ebc7a0cdfa0abcb9193f793de8725c99081`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-2035.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 83.65 | **80.95** | 73.4 / 81.1 / 88.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 69.39 | **73.22** | 66.9 / 72.9 / 80.4 | +0.0 MW | +0.0 MW |
| **SA1** | 88.44 | **85.68** | 76.3 / 85.9 / 94.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 87.00 | **84.52** | 76.5 / 85.0 / 90.9 | +0.0 MW | +0.0 MW |
| **VIC1** | 85.23 | **81.44** | 73.4 / 81.7 / 88.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 20:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6667` (`v3`: 825 · `v4`: 1516 · `v5`: 4326)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,636,981.30` vs AEMO Baseline `A$2,148,335.60` (**+488,645.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,587,198.64` vs AEMO Baseline `A$2,102,330.26` (**+484,868.38**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,782.49` vs AEMO Baseline `A$75,013.96` (**-9,231.47**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,681,468.41` (`847.5 MWh`) vs AEMO Baseline `A$2,205,717.55` (`851.1 MWh`) (**+475,750.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.51 | 8.92 | -22.5% |
| QLD1 | 10.52 | 7.85 | -25.4% |
| SA1 | 26.19 | 21.43 | -18.2% |
| TAS1 | 19.00 | 13.28 | -30.1% |
| VIC1 | 21.90 | 15.60 | -28.8% |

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
