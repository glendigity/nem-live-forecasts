# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T03:35:00+11:00`
- **Published (Sydney):** `2026-12-27T03:27:11.902813+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `0978321e49f46d9fcd5a0f60561d026c922f5d2047c19876297263e1345af282`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-0335.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 123.03 | **104.25** | 90.9 / 104.9 / 116.3 | +0.0 MW | +100.0 MW |
| **QLD1** | 100.13 | **93.45** | 82.9 / 93.6 / 103.5 | +0.0 MW | +0.0 MW |
| **SA1** | 120.44 | **113.52** | 96.4 / 112.8 / 133.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.56 | **95.30** | 81.2 / 95.9 / 107.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 114.98 | **102.50** | 88.7 / 102.5 / 116.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 03:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4872` (`v3`: 825 · `v4`: 1516 · `v5`: 2531)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,958,427.82` vs AEMO Baseline `A$1,622,914.79` (**+335,513.03**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,923,395.30` vs AEMO Baseline `A$1,589,366.75` (**+334,028.55**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,279.00` vs AEMO Baseline `A$55,495.21` (**-6,216.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,994,454.62` (`714.1 MWh`) vs AEMO Baseline `A$1,673,290.10` (`793.9 MWh`) (**+321,164.52**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.69 | 9.52 | -25.0% |
| QLD1 | 10.75 | 8.04 | -25.2% |
| SA1 | 28.85 | 23.95 | -17.0% |
| TAS1 | 19.51 | 13.40 | -31.3% |
| VIC1 | 23.33 | 16.75 | -28.2% |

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
