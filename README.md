# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-02T19:35:00+11:00`
- **Published (Sydney):** `2027-01-02T19:27:19.063127+11:00` (**`+161s`** before interval start)
- **SHA-256 Digest:** `7720a5bb99229f6bf525cd0caf38984f66f4324e2d4532c7fd50240545b59c1a`
- **DigiCert Timestamp Proof:** `receipts/20270102/seal-20270102-1935.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 76.23 | **77.48** | 68.8 / 77.7 / 85.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 70.00 | **78.99** | 69.7 / 78.9 / 88.7 | +100.0 MW | +0.0 MW |
| **SA1** | 43.20 | **64.88** | 45.9 / 63.9 / 86.5 | +0.0 MW | +0.0 MW |
| **TAS1** | 50.06 | **51.53** | 38.6 / 51.7 / 64.2 | -100.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **36.58** | 10.4 / 35.4 / 65.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-02 19:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6655` (`v3`: 825 · `v4`: 1516 · `v5`: 4314)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,630,434.49` vs AEMO Baseline `A$2,146,221.47` (**+484,213.02**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,580,769.96` vs AEMO Baseline `A$2,100,282.79` (**+480,487.17**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$65,758.70` vs AEMO Baseline `A$74,991.71` (**-9,233.01**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,658,198.56` (`955.9 MWh`) vs AEMO Baseline `A$2,184,529.98` (`923.4 MWh`) (**+473,668.58**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.52 | 8.92 | -22.6% |
| QLD1 | 10.53 | 7.86 | -25.4% |
| SA1 | 26.20 | 21.45 | -18.1% |
| TAS1 | 18.98 | 13.28 | -30.0% |
| VIC1 | 21.90 | 15.61 | -28.7% |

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
