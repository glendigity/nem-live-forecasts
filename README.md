# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T16:05:00+11:00`
- **Published (Sydney):** `2026-12-31T15:57:39.576026+11:00` (**`+141s`** before interval start)
- **SHA-256 Digest:** `bd00c1fb37c924784e2d79608687551b66800bfd623f262ef8c4eb6bac42a300`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1605.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 84.67 | **88.00** | 77.3 / 87.9 / 99.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 82.88 | **93.82** | 81.8 / 92.3 / 110.8 | +0.0 MW | +0.0 MW |
| **SA1** | -176.00 | **-141.50** | -264.7 / -123.8 / -63.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -7.31 | **-8.13** | -14.2 / -7.8 / -3.4 | -100.0 MW | +0.0 MW |
| **VIC1** | -59.47 | **-24.23** | -59.8 / -21.7 / 5.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6102` (`v3`: 825 · `v4`: 1516 · `v5`: 3761)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,438,416.28` vs AEMO Baseline `A$2,036,260.51` (**+402,155.77**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,392,815.19` vs AEMO Baseline `A$1,993,412.61` (**+399,402.59**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,299.61` vs AEMO Baseline `A$70,117.80` (**-8,818.19**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,470,770.27` (`734.2 MWh`) vs AEMO Baseline `A$2,074,823.12` (`787.8 MWh`) (**+395,947.14**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.23 | -22.9% |
| QLD1 | 10.98 | 8.16 | -25.7% |
| SA1 | 26.68 | 21.67 | -18.8% |
| TAS1 | 19.73 | 13.67 | -30.7% |
| VIC1 | 22.92 | 16.47 | -28.2% |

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
