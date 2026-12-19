# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-19T16:35:00+11:00`
- **Published (Sydney):** `2026-12-19T16:27:11.366127+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `88186885e17cc1898c49abec48ed66524ad9489718e5850c29e3b605c6a285bb`
- **DigiCert Timestamp Proof:** `receipts/20261219/seal-20261219-1635.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 0.00 | **79.96** | 46.2 / 82.0 / 105.9 | +0.0 MW | -100.0 MW |
| **QLD1** | 0.00 | **85.13** | 49.3 / 87.0 / 112.6 | +100.0 MW | -100.0 MW |
| **SA1** | -8.00 | **-9.80** | -17.7 / -9.0 / -4.8 | +0.0 MW | +0.0 MW |
| **TAS1** | -18.43 | **-18.71** | -27.2 / -18.9 / -9.3 | -100.0 MW | -100.0 MW |
| **VIC1** | -18.62 | **-19.22** | -27.0 / -19.0 / -12.3 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-19 16:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2825` (`v3`: 825 · `v4`: 1516 · `v5`: 484)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,263,013.07` vs AEMO Baseline `A$1,039,001.23` (**+224,011.83**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,242,727.34` vs AEMO Baseline `A$1,018,399.18` (**+224,328.16**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$32,509.50` vs AEMO Baseline `A$37,418.24` (**-4,908.73**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,270,547.04` (`421.9 MWh`) vs AEMO Baseline `A$1,051,898.43` (`444.0 MWh`) (**+218,648.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.92 | 11.20 | -29.6% |
| QLD1 | 13.83 | 10.14 | -26.6% |
| SA1 | 38.91 | 32.82 | -15.6% |
| TAS1 | 14.98 | 11.92 | -20.4% |
| VIC1 | 15.33 | 12.57 | -18.0% |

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
