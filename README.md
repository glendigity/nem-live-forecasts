# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-27T12:15:00+11:00`
- **Published (Sydney):** `2026-12-27T12:08:19.371348+11:00` (**`+101s`** before interval start)
- **SHA-256 Digest:** `94c12684ca77286b2c1fefedc125bc62f3006b3bfeefda7254c8fa39633f83dc`
- **DigiCert Timestamp Proof:** `receipts/20261227/seal-20261227-1215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | -6.01 | **-1.55** | -6.2 / -2.1 / 4.8 | +0.0 MW | +0.0 MW |
| **QLD1** | -5.00 | **-6.58** | -10.1 / -6.5 / -3.3 | +0.0 MW | +0.0 MW |
| **SA1** | -5.23 | **-4.28** | -10.6 / -4.5 / 2.7 | +0.0 MW | +0.0 MW |
| **TAS1** | -5.37 | **-4.28** | -9.3 / -4.6 / 2.0 | +0.0 MW | -100.0 MW |
| **VIC1** | -5.03 | **-4.10** | -9.4 / -4.2 / 1.6 | -100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-27 12:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4975` (`v3`: 825 · `v4`: 1516 · `v5`: 2634)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,021,596.52` vs AEMO Baseline `A$1,677,283.06` (**+344,313.46**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,985,383.14` vs AEMO Baseline `A$1,642,905.21` (**+342,477.93**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$49,575.37` vs AEMO Baseline `A$56,010.65` (**-6,435.28**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,034,958.51` (`403.1 MWh`) vs AEMO Baseline `A$1,698,915.86` (`245.0 MWh`) (**+336,042.65**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.57 | 9.45 | -24.9% |
| QLD1 | 10.64 | 7.96 | -25.2% |
| SA1 | 28.44 | 23.58 | -17.1% |
| TAS1 | 19.26 | 13.27 | -31.1% |
| VIC1 | 23.00 | 16.53 | -28.1% |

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
