# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T01:10:00+11:00`
- **Published (Sydney):** `2027-01-02T01:02:13.583894+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `c30b0c4129280545b9fa6d66eae2e34c64c386cf1ce0803ef15d7d30efa22303`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 74.01 | **69.97** | 62.3 / 70.2 / 77.0 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **65.36** | 59.1 / 65.4 / 71.4 | +0.0 MW | +0.0 MW |
| **SA1** | 69.11 | **68.44** | 60.5 / 68.3 / 76.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 74.47 | **73.89** | 66.6 / 74.0 / 80.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 73.33 | **72.14** | 64.8 / 72.1 / 79.7 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 01:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6462` (`v3`: 825 · `v4`: 1516 · `v5`: 4121)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,563,273.17` vs AEMO Baseline `A$2,104,735.98` (**+458,537.19**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,515,136.68` vs AEMO Baseline `A$2,060,040.98` (**+455,095.71**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$63,945.23` vs AEMO Baseline `A$72,754.04` (**-8,808.81**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,597,380.90` (`714.4 MWh`) vs AEMO Baseline `A$2,152,430.72` (`734.9 MWh`) (**+444,950.18**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.67 | 9.02 | -22.6% |
| QLD1 | 10.68 | 7.97 | -25.4% |
| SA1 | 26.33 | 21.30 | -19.1% |
| TAS1 | 19.14 | 13.38 | -30.1% |
| VIC1 | 22.28 | 15.89 | -28.7% |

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
