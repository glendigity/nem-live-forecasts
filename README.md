# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-20T10:05:00+11:00`
- **Published (Sydney):** `2026-12-20T09:57:30.211919+11:00` (**`+150s`** before interval start)
- **SHA-256 Digest:** `aa049e11c6dc6ea7974f3a32a8979c474e77afb26279e7d84f68f2e2e6f2b17e`
- **DigiCert Timestamp Proof:** `receipts/20261220/seal-20261220-1005.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 48.34 | **52.64** | 45.4 / 52.1 / 61.6 | +0.0 MW | +0.0 MW |
| **QLD1** | 40.53 | **42.66** | 36.9 / 42.2 / 50.0 | +0.0 MW | +0.0 MW |
| **SA1** | -9.11 | **-10.71** | -21.0 / -9.9 / -3.4 | +0.0 MW | +0.0 MW |
| **TAS1** | -19.83 | **-17.46** | -29.9 / -17.8 / -3.5 | +0.0 MW | +0.0 MW |
| **VIC1** | -18.62 | **-16.23** | -25.7 / -16.4 / -6.1 | +0.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-20 09:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3027` (`v3`: 825 · `v4`: 1516 · `v5`: 686)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,303,743.53` vs AEMO Baseline `A$1,074,334.63` (**+229,408.90**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,281,857.58` vs AEMO Baseline `A$1,052,352.90` (**+229,504.68**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$33,588.87` vs AEMO Baseline `A$38,748.97` (**-5,160.10**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,318,267.59` (`308.2 MWh`) vs AEMO Baseline `A$1,088,703.26` (`294.7 MWh`) (**+229,564.33**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 15.43 | 10.94 | -29.1% |
| QLD1 | 13.32 | 9.86 | -26.0% |
| SA1 | 36.70 | 30.98 | -15.6% |
| TAS1 | 14.59 | 11.59 | -20.6% |
| VIC1 | 15.13 | 12.28 | -18.9% |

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
