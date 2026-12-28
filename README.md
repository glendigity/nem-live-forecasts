# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T00:40:00+11:00`
- **Published (Sydney):** `2026-12-29T00:32:09.663507+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `a5ac3171366c8170b6717131b329c2381c75770beab38f5e928a5b8ce14c2f2e`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0040.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 129.71 | **121.36** | 110.8 / 121.3 / 132.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 111.77 | **116.96** | 107.1 / 116.2 / 128.8 | +0.0 MW | +0.0 MW |
| **SA1** | 173.48 | **140.19** | 109.0 / 141.4 / 167.7 | +100.0 MW | +100.0 MW |
| **TAS1** | 149.33 | **119.40** | 100.2 / 120.4 / 135.7 | +0.0 MW | +100.0 MW |
| **VIC1** | 163.67 | **141.10** | 123.1 / 141.7 / 157.0 | +100.0 MW | +100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 00:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5386` (`v3`: 825 · `v4`: 1516 · `v5`: 3045)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,164,766.06` vs AEMO Baseline `A$1,778,338.82` (**+386,427.23**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,125,331.01` vs AEMO Baseline `A$1,741,299.18` (**+384,031.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,035.49` vs AEMO Baseline `A$59,254.48` (**-7,218.99**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,145,492.80` (`229.2 MWh`) vs AEMO Baseline `A$1,781,716.43` (`341.3 MWh`) (**+363,776.37**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.34 | 9.36 | -24.2% |
| QLD1 | 10.52 | 7.94 | -24.5% |
| SA1 | 28.03 | 22.59 | -19.4% |
| TAS1 | 18.56 | 12.94 | -30.3% |
| VIC1 | 22.04 | 15.88 | -27.9% |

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
