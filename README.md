# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-26T11:35:00+11:00`
- **Published (Sydney):** `2026-12-26T11:27:51.498721+11:00` (**`+129s`** before interval start)
- **SHA-256 Digest:** `ef45809fc27d0b354be2aa5d3a62755c971fa724ac595a48e7f9e9733bdf94cf`
- **DigiCert Timestamp Proof:** `receipts/20261226/seal-20261226-1135.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -14.00 | **-9.51** | -14.5 / -10.1 / -2.4 | +0.0 MW | +0.0 MW |
| **QLD1** | -12.14 | **-10.95** | -15.0 / -11.2 / -6.0 | +0.0 MW | -100.0 MW |
| **SA1** | -15.42 | **-11.45** | -19.9 / -12.2 / -0.7 | +0.0 MW | +0.0 MW |
| **TAS1** | 73.09 | **-10.24** | -29.2 / -11.0 / 14.2 | +0.0 MW | +100.0 MW |
| **VIC1** | -16.43 | **-16.96** | -24.4 / -16.9 / -9.9 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-26 11:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4699` (`v3`: 825 · `v4`: 1516 · `v5`: 2358)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,932,780.99` vs AEMO Baseline `A$1,611,532.95` (**+321,248.04**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,898,870.75` vs AEMO Baseline `A$1,578,824.12` (**+320,046.63**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$48,331.42` vs AEMO Baseline `A$54,460.58` (**-6,129.16**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,947,239.83` (`479.5 MWh`) vs AEMO Baseline `A$1,633,215.60` (`421.5 MWh`) (**+314,024.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.90 | 9.64 | -25.3% |
| QLD1 | 10.92 | 8.15 | -25.4% |
| SA1 | 29.64 | 24.60 | -17.0% |
| TAS1 | 19.32 | 13.57 | -29.8% |
| VIC1 | 23.92 | 17.15 | -28.3% |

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
