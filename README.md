# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-21T22:35:00+11:00`
- **Published (Sydney):** `2026-12-21T22:27:10.524127+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `14d0313d08ab7166e7174b8f520a17907ad24aa1fa74c2c3e2ded8acab70e00a`
- **DigiCert Timestamp Proof:** `receipts/20261221/seal-20261221-2235.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.87 | **100.22** | 91.2 / 100.8 / 107.7 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.09 | **94.94** | 87.9 / 94.9 / 101.9 | +0.0 MW | +0.0 MW |
| **SA1** | 101.33 | **103.45** | 92.1 / 103.5 / 114.3 | +0.0 MW | +0.0 MW |
| **TAS1** | 97.64 | **95.53** | 87.5 / 96.0 / 101.8 | +0.0 MW | +0.0 MW |
| **VIC1** | 96.20 | **95.71** | 85.9 / 95.9 / 104.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-21 22:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3452` (`v3`: 825 · `v4`: 1516 · `v5`: 1111)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,494,092.66` vs AEMO Baseline `A$1,237,622.41` (**+256,470.25**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,468,845.19` vs AEMO Baseline `A$1,212,591.94` (**+256,253.26**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$38,588.95` vs AEMO Baseline `A$44,559.26` (**-5,970.32**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,491,393.80` (`354.4 MWh`) vs AEMO Baseline `A$1,247,083.86` (`414.9 MWh`) (**+244,309.94**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.60 | 10.55 | -27.7% |
| QLD1 | 12.62 | 9.32 | -26.2% |
| SA1 | 34.64 | 28.56 | -17.6% |
| TAS1 | 16.45 | 12.64 | -23.2% |
| VIC1 | 17.87 | 13.21 | -26.1% |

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
