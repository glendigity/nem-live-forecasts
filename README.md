# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T05:30:00+11:00`
- **Published (Sydney):** `2027-01-02T05:23:09.780400+11:00` (**`+111s`** before interval start)
- **SHA-256 Digest:** `e926d6af589961a1917b8658b3fe683c6e0a670f2d325f768e0324f612f1bb42`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-0530.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 67.75 | **65.21** | 58.0 / 65.4 / 72.0 | +100.0 MW | +100.0 MW |
| **QLD1** | 56.80 | **59.20** | 52.9 / 59.1 / 65.7 | +0.0 MW | +0.0 MW |
| **SA1** | 71.12 | **73.73** | 63.7 / 73.4 / 85.2 | +100.0 MW | +100.0 MW |
| **TAS1** | 81.58 | **83.27** | 72.8 / 82.9 / 95.4 | +0.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **84.36** | 73.2 / 84.0 / 97.2 | +0.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 05:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6509` (`v3`: 825 · `v4`: 1516 · `v5`: 4168)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,574,802.31` vs AEMO Baseline `A$2,109,283.16` (**+465,519.15**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,526,507.49` vs AEMO Baseline `A$2,064,529.83` (**+461,977.67**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$64,314.02` vs AEMO Baseline `A$73,127.90` (**-8,813.89**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,595,442.15` (`542.6 MWh`) vs AEMO Baseline `A$2,151,762.08` (`671.6 MWh`) (**+443,680.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.61 | 8.98 | -22.7% |
| QLD1 | 10.64 | 7.93 | -25.4% |
| SA1 | 26.18 | 21.18 | -19.1% |
| TAS1 | 19.05 | 13.32 | -30.1% |
| VIC1 | 22.18 | 15.81 | -28.7% |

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
