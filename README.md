# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T10:30:00+11:00`
- **Published (Sydney):** `2026-12-20T10:22:08.268222+11:00` (**`+172s`** before interval start)
- **SHA-256 Digest:** `bde9a614ee0553e05ae0e8562d84d431ae3c9ad5760c6b79588b27989a1dec4f`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1030.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 53.11 | **55.64** | 47.9 / 55.4 / 64.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 42.31 | **43.06** | 36.6 / 42.9 / 50.2 | +0.0 MW | +0.0 MW |
| **SA1** | -15.42 | **-16.33** | -24.9 / -15.8 / -9.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -36.80 | **-20.67** | -40.2 / -22.4 / 5.2 | +0.0 MW | -100.0 MW |
| **VIC1** | -34.55 | **-24.14** | -38.9 / -24.8 / -7.0 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 10:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3031` (`v3`: 825 · `v4`: 1516 · `v5`: 690)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,334.63` (**+229,408.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,352.90` (**+229,504.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,616.54` vs AEMO Baseline `A$38,776.68` (**-5,160.14**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,348.97` (`308.2 MWh`) vs AEMO Baseline `A$1,088,613.73` (`294.7 MWh`) (**+229,735.24**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.42 | 10.94 | -29.1% |
| QLD1 | 13.30 | 9.85 | -26.0% |
| SA1 | 36.66 | 30.94 | -15.6% |
| TAS1 | 14.58 | 11.59 | -20.6% |
| VIC1 | 15.12 | 12.27 | -18.9% |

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
