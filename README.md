# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T13:45:00+11:00`
- **Published (Sydney):** `2026-12-21T13:37:13.480530+11:00` (**`+167s`** before interval start)
- **SHA-256 Digest:** `2b1c45cdcc0cfdb0ee270a00b91d88eae5c0b432cb2bb945690029be651c6056`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1345.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.07 | **51.27** | 41.2 / 51.5 / 60.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 8.02 | **39.56** | 20.1 / 38.1 / 62.7 | +0.0 MW | +0.0 MW |
| **SA1** | 0.84 | **40.10** | 13.0 / 37.7 / 73.3 | -100.0 MW | -100.0 MW |
| **TAS1** | 16.56 | **44.00** | 22.9 / 42.8 / 68.8 | +0.0 MW | -100.0 MW |
| **VIC1** | 15.50 | **40.66** | 22.9 / 39.6 / 61.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 13:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3353` (`v3`: 825 · `v4`: 1516 · `v5`: 1012)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,386,734.10` vs AEMO Baseline `A$1,133,363.11` (**+253,370.99**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,362,742.68` vs AEMO Baseline `A$1,109,578.26` (**+253,164.42**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$37,313.89` vs AEMO Baseline `A$43,118.79` (**-5,804.90**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,396,355.80` (`421.2 MWh`) vs AEMO Baseline `A$1,141,017.76` (`250.2 MWh`) (**+255,338.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.84 | 10.67 | -28.1% |
| QLD1 | 12.73 | 9.41 | -26.0% |
| SA1 | 34.37 | 28.83 | -16.1% |
| TAS1 | 14.83 | 11.54 | -22.2% |
| VIC1 | 15.74 | 12.07 | -23.3% |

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
