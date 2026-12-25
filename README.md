# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T06:10:00+11:00`
- **Published (Sydney):** `2026-12-26T06:02:12.672273+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `390bb508361fdea9001d0f19ace7a0d0f3152f56390dc8f0fbc4da784694fb5b`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-0610.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 79.96 | **71.43** | 60.6 / 72.0 / 80.8 | +100.0 MW | +100.0 MW |
| **QLD1** | 78.09 | **75.91** | 65.5 / 76.2 / 85.3 | +100.0 MW | +100.0 MW |
| **SA1** | 30.25 | **28.93** | 20.7 / 28.8 / 37.5 | +100.0 MW | +100.0 MW |
| **TAS1** | 40.12 | **-3.06** | -26.4 / -4.0 / 25.2 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.00 | **-1.60** | -5.8 / -1.5 / 2.3 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4642` (`v3`: 825 · `v4`: 1516 · `v5`: 2301)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,919,948.02` vs AEMO Baseline `A$1,602,511.44` (**+317,436.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,886,519.26` vs AEMO Baseline `A$1,570,135.95` (**+316,383.31**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,160.65` vs AEMO Baseline `A$54,290.29` (**-6,129.64**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,937,215.42` (`700.8 MWh`) vs AEMO Baseline `A$1,629,029.49` (`666.0 MWh`) (**+308,185.93**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.97 | 9.69 | -25.3% |
| QLD1 | 11.00 | 8.21 | -25.4% |
| SA1 | 29.94 | 24.85 | -17.0% |
| TAS1 | 19.23 | 13.58 | -29.4% |
| VIC1 | 24.17 | 17.31 | -28.4% |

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
