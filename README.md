# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T05:10:00+11:00`
- **Published (Sydney):** `2027-01-01T05:02:11.541404+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `3c2ec95bed858a01f4c08cb869afafca565e85b2b101b2b11a59ab3d51a643cd`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-0510.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.95 | **86.66** | 77.3 / 86.7 / 96.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 78.37 | **80.25** | 72.6 / 80.0 / 88.5 | +0.0 MW | +100.0 MW |
| **SA1** | 87.10 | **84.50** | 73.5 / 84.6 / 95.3 | +100.0 MW | +100.0 MW |
| **TAS1** | 90.14 | **86.78** | 76.9 / 87.2 / 95.2 | +100.0 MW | +100.0 MW |
| **VIC1** | 88.45 | **84.84** | 75.2 / 84.9 / 94.2 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 04:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6248` (`v3`: 825 · `v4`: 1516 · `v5`: 3907)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,470,588.97` vs AEMO Baseline `A$2,043,489.53` (**+427,099.45**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,424,335.40` vs AEMO Baseline `A$2,000,262.66` (**+424,072.74**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,598.09` vs AEMO Baseline `A$71,539.63` (**-8,941.55**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,506,132.93` (`700.4 MWh`) vs AEMO Baseline `A$2,105,372.14` (`852.9 MWh`) (**+400,760.79**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.85 | 9.16 | -22.7% |
| QLD1 | 10.88 | 8.10 | -25.6% |
| SA1 | 26.44 | 21.49 | -18.7% |
| TAS1 | 19.43 | 13.51 | -30.5% |
| VIC1 | 22.57 | 16.22 | -28.1% |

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
