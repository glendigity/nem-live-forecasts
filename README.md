# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-31T20:50:00+11:00`
- **Published (Sydney):** `2026-12-31T20:42:21.053238+11:00` (**`+159s`** before interval start)
- **SHA-256 Digest:** `24c7547c49f629d1970d69bff19117d351be55336365db5b1e21db7b71cd86d5`
- **DigiCert Timestamp Proof:** `receipts/20261231/seal-20261231-2050.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 98.49 | **95.12** | 88.2 / 95.3 / 101.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 101.49 | **106.90** | 99.2 / 106.4 / 116.0 | +0.0 MW | +0.0 MW |
| **SA1** | 83.97 | **82.49** | 73.9 / 82.8 / 89.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 88.49 | **87.26** | 80.1 / 87.6 / 93.0 | +100.0 MW | +0.0 MW |
| **VIC1** | 81.68 | **80.12** | 72.6 / 80.4 / 86.7 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-31 20:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6157` (`v3`: 825 · `v4`: 1516 · `v5`: 3816)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,458,167.88` vs AEMO Baseline `A$2,042,228.84` (**+415,939.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,412,064.31` vs AEMO Baseline `A$1,999,018.65` (**+413,045.66**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$61,702.19` vs AEMO Baseline `A$70,559.90` (**-8,857.72**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,503,606.28` (`863.1 MWh`) vs AEMO Baseline `A$2,101,136.07` (`871.0 MWh`) (**+402,470.21**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.96 | 9.25 | -22.7% |
| QLD1 | 10.96 | 8.18 | -25.4% |
| SA1 | 26.75 | 21.75 | -18.7% |
| TAS1 | 19.64 | 13.65 | -30.5% |
| VIC1 | 22.83 | 16.41 | -28.1% |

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
