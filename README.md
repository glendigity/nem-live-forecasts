# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T17:15:00+11:00`
- **Published (Sydney):** `2026-12-20T17:07:15.573106+11:00` (**`+165s`** before interval start)
- **SHA-256 Digest:** `66876da60a23f9ed2170e0c507fdf005edc672ce931e27a2785bb472f943b436`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1715.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 46.54 | **46.88** | 35.2 / 46.9 / 58.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 39.10 | **38.65** | 28.6 / 38.5 / 49.4 | +0.0 MW | +0.0 MW |
| **SA1** | -4.22 | **15.90** | -2.0 / 12.3 / 44.6 | -100.0 MW | -100.0 MW |
| **TAS1** | 0.01 | **19.96** | 3.3 / 17.0 / 46.0 | +0.0 MW | -17.6 MW |
| **VIC1** | 0.01 | **21.83** | 7.2 / 19.7 / 42.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 17:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3113` (`v3`: 825 · `v4`: 1516 · `v5`: 772)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,314,319.16` vs AEMO Baseline `A$1,082,626.09` (**+231,693.07**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,291,777.06` vs AEMO Baseline `A$1,059,993.34` (**+231,783.72**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$34,206.37` vs AEMO Baseline `A$39,356.65` (**-5,150.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,339,690.35` (`863.0 MWh`) vs AEMO Baseline `A$1,103,603.77` (`694.2 MWh`) (**+236,086.57**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.18 | 10.84 | -28.6% |
| QLD1 | 13.11 | 9.72 | -25.9% |
| SA1 | 35.86 | 30.32 | -15.5% |
| TAS1 | 15.26 | 11.87 | -22.2% |
| VIC1 | 16.30 | 12.57 | -22.9% |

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
