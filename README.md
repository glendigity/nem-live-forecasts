# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T12:20:00+11:00`
- **Published (Sydney):** `2027-01-02T12:13:07.781230+11:00` (**`+113s`** before interval start)
- **SHA-256 Digest:** `5c6a1e0e36e6ce2e68fa265cbb8d95b4357afa0d2f969e27a02685846e3b8cf6`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1220.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 1.28 | **3.88** | -1.7 / 3.6 / 10.1 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.01 | **-8.41** | -12.8 / -8.3 / -4.5 | +0.0 MW | +0.0 MW |
| **SA1** | -130.00 | **-119.89** | -156.7 / -120.6 / -79.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.96 | **-27.15** | -49.4 / -26.1 / -7.7 | +0.0 MW | +0.0 MW |
| **VIC1** | -55.58 | **-29.73** | -47.9 / -30.0 / -11.3 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6583` (`v3`: 825 · `v4`: 1516 · `v5`: 4242)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,618,034.45` vs AEMO Baseline `A$2,140,016.15` (**+478,018.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,568,848.36` vs AEMO Baseline `A$2,094,570.61` (**+474,277.75**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,153.93` vs AEMO Baseline `A$74,609.66` (**-9,455.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,634,002.29` (`581.7 MWh`) vs AEMO Baseline `A$2,169,180.27` (`468.7 MWh`) (**+464,822.02**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.57 | 8.94 | -22.7% |
| QLD1 | 10.56 | 7.87 | -25.5% |
| SA1 | 26.02 | 21.07 | -19.0% |
| TAS1 | 18.94 | 13.25 | -30.0% |
| VIC1 | 22.01 | 15.68 | -28.8% |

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
