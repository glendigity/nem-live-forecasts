# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T14:55:00+11:00`
- **Published (Sydney):** `2026-12-31T14:47:58.551547+11:00` (**`+122s`** before interval start)
- **SHA-256 Digest:** `ea2a987daeb5821457b833fdf5bc46a8540c9501b310224303b2f4fa5ed3fa0a`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-1455.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 82.15 | **84.38** | 73.3 / 84.1 / 96.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 71.69 | **75.45** | 65.3 / 74.7 / 87.9 | +0.0 MW | +0.0 MW |
| **SA1** | -349.86 | **-287.19** | -553.9 / -253.4 / -96.2 | -100.0 MW | -100.0 MW |
| **TAS1** | -20.59 | **-16.64** | -25.6 / -17.3 / -5.5 | -100.0 MW | -100.0 MW |
| **VIC1** | -19.22 | **-17.24** | -27.6 / -17.4 / -6.5 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 14:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6093` (`v3`: 825 · `v4`: 1516 · `v5`: 3752)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,423,093.68` vs AEMO Baseline `A$2,027,007.36` (**+396,086.32**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,377,595.80` vs AEMO Baseline `A$1,984,334.99` (**+393,260.81**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,251.30` vs AEMO Baseline `A$70,068.61` (**-8,817.30**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,453,688.12` (`655.8 MWh`) vs AEMO Baseline `A$2,058,753.26` (`642.7 MWh`) (**+394,934.86**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.97 | 9.22 | -23.0% |
| QLD1 | 10.98 | 8.15 | -25.7% |
| SA1 | 26.68 | 21.64 | -18.9% |
| TAS1 | 19.74 | 13.67 | -30.8% |
| VIC1 | 22.95 | 16.49 | -28.2% |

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
