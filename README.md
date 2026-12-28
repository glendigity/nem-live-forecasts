# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T16:30:00+11:00`
- **Published (Sydney):** `2026-12-28T16:22:15.299979+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `df8fcb86b4318bf5f01e9b23fec00fdd9ccdcd3ac31596f08df6b558b17b3236`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-1630.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.89 | **105.80** | 95.6 / 105.3 / 117.9 | +0.0 MW | +0.0 MW |
| **QLD1** | 92.53 | **99.88** | 89.6 / 98.6 / 114.6 | +0.0 MW | +0.0 MW |
| **SA1** | -259.38 | **-111.84** | -248.2 / -104.5 / -1.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.12 | **76.71** | 69.0 / 76.0 / 87.0 | +0.0 MW | +0.0 MW |
| **VIC1** | 70.59 | **80.94** | 67.8 / 79.3 / 99.9 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5293` (`v3`: 825 · `v4`: 1516 · `v5`: 2952)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,107,814.47` vs AEMO Baseline `A$1,744,505.89` (**+363,308.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,069,034.99` vs AEMO Baseline `A$1,708,049.58` (**+360,985.41**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,600.11` vs AEMO Baseline `A$58,730.59` (**-7,130.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,122,858.73` (`620.5 MWh`) vs AEMO Baseline `A$1,763,416.68` (`572.7 MWh`) (**+359,442.05**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.38 | 9.37 | -24.3% |
| QLD1 | 10.49 | 7.88 | -24.9% |
| SA1 | 27.90 | 22.69 | -18.7% |
| TAS1 | 18.74 | 13.03 | -30.5% |
| VIC1 | 22.27 | 16.00 | -28.1% |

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
