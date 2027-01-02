# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T11:10:00+11:00`
- **Published (Sydney):** `2027-01-02T11:03:28.883362+11:00` (**`+92s`** before interval start)
- **SHA-256 Digest:** `ec647c208be384c8b252322bb37cb775f93672473fdea64d4eb789facb8ae4ed`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1110.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -5.17 | **3.73** | -2.5 / 2.5 / 13.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.79 | **-9.30** | -13.6 / -9.2 / -5.4 | +0.0 MW | +0.0 MW |
| **SA1** | -135.00 | **-127.27** | -177.1 / -126.7 / -77.1 | -100.0 MW | +0.0 MW |
| **TAS1** | 50.04 | **32.04** | 0.8 / 33.4 / 60.2 | +100.0 MW | +0.0 MW |
| **VIC1** | -25.33 | **-22.92** | -33.1 / -23.1 / -12.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6574` (`v3`: 825 · `v4`: 1516 · `v5`: 4233)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,614,375.14` vs AEMO Baseline `A$2,140,006.18` (**+474,368.96**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,565,214.31` vs AEMO Baseline `A$2,094,561.13` (**+470,653.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,094.71` vs AEMO Baseline `A$74,575.03` (**-9,480.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,630,390.74` (`558.4 MWh`) vs AEMO Baseline `A$2,169,008.16` (`468.3 MWh`) (**+461,382.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.58 | 8.95 | -22.7% |
| QLD1 | 10.57 | 7.88 | -25.5% |
| SA1 | 26.04 | 21.08 | -19.0% |
| TAS1 | 18.93 | 13.25 | -30.0% |
| VIC1 | 22.03 | 15.70 | -28.8% |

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
