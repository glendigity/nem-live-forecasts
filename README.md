# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T13:00:00+11:00`
- **Published (Sydney):** `2026-12-20T12:52:35.088462+11:00` (**`+145s`** before interval start)
- **SHA-256 Digest:** `4a240dc98abec5decd96615c7796f42a937b253a84c7cc3fdc76f210d282a21d`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1300.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.07 | **51.15** | 43.5 / 51.0 / 59.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 43.30 | **46.48** | 39.1 / 46.1 / 55.0 | +0.0 MW | +0.0 MW |
| **SA1** | -5.19 | **-7.07** | -15.2 / -6.4 / -1.5 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.39 | **-8.38** | -42.0 / -6.6 / 21.2 | +100.0 MW | -100.0 MW |
| **VIC1** | -44.35 | **-17.35** | -39.6 / -17.0 / 3.8 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3061` (`v3`: 825 · `v4`: 1516 · `v5`: 720)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,518.52` vs AEMO Baseline `A$1,075,819.95` (**+227,698.57**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,582.57` vs AEMO Baseline `A$1,053,738.22` (**+227,844.35**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,762.35` vs AEMO Baseline `A$38,923.83` (**-5,161.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,779.85` (`320.9 MWh`) vs AEMO Baseline `A$1,089,845.96` (`353.5 MWh`) (**+228,933.89**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.30 | 10.89 | -28.9% |
| QLD1 | 13.21 | 9.78 | -25.9% |
| SA1 | 36.32 | 30.68 | -15.5% |
| TAS1 | 14.61 | 11.52 | -21.2% |
| VIC1 | 15.14 | 12.22 | -19.2% |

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
