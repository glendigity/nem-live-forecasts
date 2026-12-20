# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T22:55:00+11:00`
- **Published (Sydney):** `2026-12-20T22:47:13.137488+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `3e14f08bd9289776dca96b4efe2a63c220e973efdb3378e0dd638d612b2112f4`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-2255.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 90.68 | **85.65** | 79.0 / 86.0 / 91.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 78.08 | **78.85** | 73.5 / 78.9 / 84.1 | +0.0 MW | +0.0 MW |
| **SA1** | 80.11 | **80.04** | 64.1 / 80.7 / 93.8 | +0.0 MW | +0.0 MW |
| **TAS1** | 120.21 | **113.41** | 101.9 / 114.3 / 121.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 84.10 | **81.31** | 72.7 / 81.6 / 88.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 22:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3178` (`v3`: 825 · `v4`: 1516 · `v5`: 837)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,356,137.57` vs AEMO Baseline `A$1,101,928.82` (**+254,208.75**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,333,090.54` vs AEMO Baseline `A$1,078,877.93` (**+254,212.61**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$36,150.23` vs AEMO Baseline `A$41,599.02` (**-5,448.79**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,369,276.52` (`492.4 MWh`) vs AEMO Baseline `A$1,129,981.81` (`611.5 MWh`) (**+239,294.70**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.04 | 10.75 | -28.5% |
| QLD1 | 12.96 | 9.63 | -25.7% |
| SA1 | 35.55 | 29.89 | -15.9% |
| TAS1 | 15.21 | 11.85 | -22.1% |
| VIC1 | 16.22 | 12.48 | -23.0% |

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
