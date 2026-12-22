# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T11:50:00+11:00`
- **Published (Sydney):** `2026-12-22T11:43:13.625318+11:00` (**`+107s`** before interval start)
- **SHA-256 Digest:** `76501085398c4491efcd74b17b507be0c749c77803a291e42ed5795ab4e5dee6`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 80.12 | **81.96** | 70.9 / 81.8 / 93.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 76.45 | **77.95** | 69.5 / 77.7 / 87.2 | +0.0 MW | +0.0 MW |
| **SA1** | -29.02 | **-12.56** | -28.1 / -15.3 / 11.7 | +0.0 MW | -100.0 MW |
| **TAS1** | 73.10 | **25.51** | -4.7 / 22.5 / 68.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 11.54 | **22.15** | 9.8 / 19.7 / 42.8 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 11:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3607` (`v3`: 825 · `v4`: 1516 · `v5`: 1266)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,518,621.89` vs AEMO Baseline `A$1,270,072.23` (**+248,549.66**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,492,328.98` vs AEMO Baseline `A$1,243,877.37` (**+248,451.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$39,263.62` vs AEMO Baseline `A$45,222.12` (**-5,958.50**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,540,038.52` (`508.0 MWh`) vs AEMO Baseline `A$1,281,761.04` (`339.2 MWh`) (**+258,277.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.30 | 10.28 | -28.1% |
| QLD1 | 12.22 | 9.05 | -25.9% |
| SA1 | 33.55 | 27.62 | -17.7% |
| TAS1 | 16.58 | 12.72 | -23.3% |
| VIC1 | 18.48 | 13.33 | -27.9% |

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
