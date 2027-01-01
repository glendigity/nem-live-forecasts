# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T00:25:00+11:00`
- **Published (Sydney):** `2027-01-02T00:17:15.516684+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `862cfd1bec669b5b863d2ea3a5158db0e444bd3d4b7ee2eee367519df5a2cfb2`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0025.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.95 | **73.25** | 66.1 / 73.6 / 79.4 | +0.0 MW | +100.0 MW |
| **QLD1** | 73.41 | **72.67** | 66.3 / 72.7 / 78.9 | +100.0 MW | +0.0 MW |
| **SA1** | 75.11 | **74.60** | 66.4 / 74.4 / 83.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 82.50 | **80.31** | 72.8 / 80.6 / 87.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **79.65** | 71.8 / 79.7 / 87.6 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6450` (`v3`: 825 · `v4`: 1516 · `v5`: 4109)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,561,009.15` vs AEMO Baseline `A$2,102,544.29` (**+458,464.86**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,512,905.99` vs AEMO Baseline `A$2,057,882.62` (**+455,023.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,903.66` vs AEMO Baseline `A$72,712.10` (**-8,808.44**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,596,377.48` (`750.5 MWh`) vs AEMO Baseline `A$2,151,666.88` (`771.1 MWh`) (**+444,710.60**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.68 | 9.03 | -22.6% |
| QLD1 | 10.69 | 7.98 | -25.4% |
| SA1 | 26.37 | 21.33 | -19.1% |
| TAS1 | 19.17 | 13.40 | -30.1% |
| VIC1 | 22.31 | 15.91 | -28.7% |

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
