# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T10:30:00+11:00`
- **Published (Sydney):** `2027-01-01T10:23:14.629295+11:00` (**`+106s`** before interval start)
- **SHA-256 Digest:** `f822eb789e54bc9b074fb3f3bdc64ca38ddd9ab78eb9614750608c8069276eb2`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -7.77 | **-3.65** | -8.1 / -4.2 / 2.5 | +0.0 MW | +0.0 MW |
| **QLD1** | -7.00 | **-5.70** | -9.4 / -6.1 / -0.6 | +0.0 MW | +0.0 MW |
| **SA1** | -229.01 | **-167.12** | -290.2 / -157.2 / -65.4 | -100.0 MW | +0.0 MW |
| **TAS1** | -17.01 | **-12.71** | -24.2 / -14.2 / 4.3 | +0.0 MW | +0.0 MW |
| **VIC1** | -15.92 | **-17.40** | -27.7 / -17.4 / -6.5 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6310` (`v3`: 825 · `v4`: 1516 · `v5`: 3969)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,522,462.33` vs AEMO Baseline `A$2,091,088.06` (**+431,374.27**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,475,242.29` vs AEMO Baseline `A$2,047,004.34` (**+428,237.95**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,995.74` vs AEMO Baseline `A$71,873.49` (**-8,877.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,538,238.02` (`438.0 MWh`) vs AEMO Baseline `A$2,118,877.82` (`505.8 MWh`) (**+419,360.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.83 | 9.15 | -22.7% |
| QLD1 | 10.85 | 8.07 | -25.6% |
| SA1 | 26.34 | 21.37 | -18.9% |
| TAS1 | 19.37 | 13.50 | -30.3% |
| VIC1 | 22.44 | 16.12 | -28.2% |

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
