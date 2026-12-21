# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T17:10:00+11:00`
- **Published (Sydney):** `2026-12-21T17:02:09.760260+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a6b61f5511580135eee4674448f6975e4e906431e83b64737cc56691caae991a`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-1710.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 66.24 | **87.48** | 70.3 / 86.9 / 107.4 | +0.0 MW | +0.0 MW |
| **QLD1** | 55.53 | **84.62** | 67.6 / 83.5 / 105.2 | +0.0 MW | -100.0 MW |
| **SA1** | 48.38 | **163.45** | 86.1 / 148.7 / 278.5 | +0.0 MW | -100.0 MW |
| **TAS1** | 108.80 | **154.88** | 109.9 / 154.4 / 204.2 | +0.0 MW | -100.0 MW |
| **VIC1** | 123.90 | **206.43** | 142.3 / 202.2 / 284.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 16:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3388` (`v3`: 825 · `v4`: 1516 · `v5`: 1047)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,352,769.48` vs AEMO Baseline `A$1,092,745.07` (**+260,024.41**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,328,190.05` vs AEMO Baseline `A$1,068,338.15` (**+259,851.90**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,277.13` vs AEMO Baseline `A$44,091.61` (**-5,814.48**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,410,951.18` (`929.9 MWh`) vs AEMO Baseline `A$1,140,305.35` (`790.3 MWh`) (**+270,645.83**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.74 | 10.63 | -27.9% |
| QLD1 | 12.77 | 9.40 | -26.4% |
| SA1 | 34.52 | 28.66 | -17.0% |
| TAS1 | 14.85 | 11.53 | -22.3% |
| VIC1 | 15.75 | 12.11 | -23.1% |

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
