# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T09:50:00+11:00`
- **Published (Sydney):** `2026-12-24T09:42:27.448967+11:00` (**`+153s`** before interval start)
- **SHA-256 Digest:** `1ff6d49360d22228cd69cee6f38b384700fbb3ad2c800fe76bcc873784f9f3b5`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0950.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 39.01 | **39.88** | 32.1 / 39.6 / 48.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 36.13 | **38.70** | 30.6 / 38.3 / 48.3 | +0.0 MW | +0.0 MW |
| **SA1** | -6.00 | **-5.91** | -11.0 / -6.0 / -0.6 | +0.0 MW | +0.0 MW |
| **TAS1** | -37.16 | **-20.53** | -37.7 / -22.2 / 2.0 | +0.0 MW | +0.0 MW |
| **VIC1** | -34.89 | **-20.66** | -32.9 / -21.3 / -6.4 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4141` (`v3`: 825 · `v4`: 1516 · `v5`: 1800)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,859,310.87` vs AEMO Baseline `A$1,562,259.44` (**+297,051.43**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,828,200.95` vs AEMO Baseline `A$1,531,809.58` (**+296,391.37**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,551.01` vs AEMO Baseline `A$51,692.10` (**-6,141.09**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,873,704.94` (`461.7 MWh`) vs AEMO Baseline `A$1,582,774.46` (`291.1 MWh`) (**+290,930.48**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.47 | 9.89 | -26.5% |
| QLD1 | 11.57 | 8.63 | -25.4% |
| SA1 | 32.96 | 27.27 | -17.3% |
| TAS1 | 19.51 | 13.78 | -29.4% |
| VIC1 | 25.42 | 18.23 | -28.3% |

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
