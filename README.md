# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-23T12:50:00+11:00`
- **Published (Sydney):** `2026-12-23T12:42:18.397854+11:00` (**`+162s`** before interval start)
- **SHA-256 Digest:** `a082617b476f7c73daba0b0740f28312e4d0dd365f8064eddd1c14d2664b30f3`
- **DigiCert Timestamp Proof:** `receipts/20261223/seal-20261223-1250.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 75.06 | **82.53** | 69.7 / 81.7 / 98.5 | +0.0 MW | +0.0 MW |
| **QLD1** | 65.50 | **68.30** | 59.8 / 68.0 / 77.9 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-10.22** | -15.6 / -9.9 / -6.2 | +0.0 MW | +0.0 MW |
| **TAS1** | 25.14 | **-2.64** | -21.1 / -3.2 / 18.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -5.09 | **-4.34** | -9.4 / -4.6 / 1.4 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-23 12:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3895` (`v3`: 825 · `v4`: 1516 · `v5`: 1554)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,821,475.30` vs AEMO Baseline `A$1,536,329.30` (**+285,146.00**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,791,849.79` vs AEMO Baseline `A$1,507,090.76` (**+284,759.03**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$44,463.26` vs AEMO Baseline `A$50,538.57` (**-6,075.31**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,843,257.16` (`561.3 MWh`) vs AEMO Baseline `A$1,554,529.42` (`280.4 MWh`) (**+288,727.74**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.70 | 9.99 | -27.1% |
| QLD1 | 11.78 | 8.75 | -25.7% |
| SA1 | 34.34 | 28.32 | -17.6% |
| TAS1 | 17.78 | 13.90 | -21.8% |
| VIC1 | 26.76 | 19.09 | -28.7% |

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
