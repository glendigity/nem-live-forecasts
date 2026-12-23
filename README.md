# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-24T06:00:00+11:00`
- **Published (Sydney):** `2026-12-24T05:52:12.403190+11:00` (**`+168s`** before interval start)
- **SHA-256 Digest:** `5760ce9aaf4bc42edbe5926dcaa670862ce22f1a762898f8c260da7649d4916c`
- **DigiCert Timestamp Proof:** `receipts/20261224/seal-20261224-0600.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 106.67 | **100.78** | 92.0 / 100.9 / 109.3 | +0.0 MW | +0.0 MW |
| **QLD1** | 105.08 | **107.10** | 98.1 / 106.8 / 116.9 | +0.0 MW | +0.0 MW |
| **SA1** | 40.43 | **39.01** | 31.5 / 39.0 / 46.4 | +0.0 MW | +0.0 MW |
| **TAS1** | 24.20 | **6.98** | -9.1 / 6.9 / 23.3 | +0.0 MW | +0.0 MW |
| **VIC1** | 0.01 | **-0.23** | -4.2 / -0.5 / 4.6 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-24 05:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `4094` (`v3`: 825 · `v4`: 1516 · `v5`: 1753)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,857,774.51` vs AEMO Baseline `A$1,558,156.11` (**+299,618.40**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,827,165.70` vs AEMO Baseline `A$1,527,890.83` (**+299,274.86**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$45,230.84` vs AEMO Baseline `A$51,341.26` (**-6,110.42**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,853,383.23` (`441.6 MWh`) vs AEMO Baseline `A$1,563,781.19` (`357.5 MWh`) (**+289,602.04**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 13.48 | 9.91 | -26.5% |
| QLD1 | 11.59 | 8.63 | -25.5% |
| SA1 | 32.93 | 27.21 | -17.4% |
| TAS1 | 19.49 | 13.81 | -29.1% |
| VIC1 | 25.64 | 18.37 | -28.3% |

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
