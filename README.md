# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2027-01-01T10:05:00+11:00`
- **Published (Sydney):** `2027-01-01T09:57:44.969223+11:00` (**`+136s`** before interval start)
- **SHA-256 Digest:** `c74723b5ac0595de3b997c66fd726303a30c90910eb9b0aa4984629be2e8a679`
- **DigiCert Timestamp Proof:** `receipts/20270101/seal-20270101-1005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.28 | **0.10** | -4.5 / -0.6 / 7.0 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.38 | **-5.06** | -8.7 / -5.3 / -0.6 | +0.0 MW | +0.0 MW |
| **SA1** | -380.26 | **-152.64** | -335.3 / -129.9 / -35.5 | -100.0 MW | -82.4 MW |
| **TAS1** | -19.75 | **-12.20** | -26.9 / -14.4 / 10.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.48 | **-19.02** | -30.2 / -19.1 / -7.2 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2027-01-01 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `6305` (`v3`: 825 · `v4`: 1516 · `v5`: 3964)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,517,540.00` vs AEMO Baseline `A$2,086,412.30` (**+431,127.70**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,470,361.62` vs AEMO Baseline `A$2,042,368.77` (**+427,992.85**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$62,961.14` vs AEMO Baseline `A$71,838.89` (**-8,877.75**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,533,322.76` (`399.6 MWh`) vs AEMO Baseline `A$2,114,207.67` (`468.7 MWh`) (**+419,115.10**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 11.84 | 9.15 | -22.7% |
| QLD1 | 10.85 | 8.08 | -25.6% |
| SA1 | 26.34 | 21.37 | -18.9% |
| TAS1 | 19.38 | 13.51 | -30.3% |
| VIC1 | 22.45 | 16.13 | -28.2% |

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
