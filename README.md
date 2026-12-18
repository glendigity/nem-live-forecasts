# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-18T15:55:00+11:00`
- **Published (Sydney):** `2026-12-18T15:47:09.332473+11:00` (**`+171s`** before interval start)
- **SHA-256 Digest:** `41914762b1287df03110e6b592398ec9a0f231ac02e2478e86e2cb096ec2fa6e`
- **DigiCert Timestamp Proof:** `receipts/20261218/seal-20261218-1555.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 101.11 | **129.53** | 94.8 / 126.8 / 172.3 | +100.0 MW | +0.0 MW |
| **QLD1** | 173.97 | **170.76** | 140.9 / 170.5 / 201.8 | +0.0 MW | +0.0 MW |
| **SA1** | -8.00 | **-10.56** | -19.1 / -9.6 / -5.9 | +0.0 MW | +0.0 MW |
| **TAS1** | -47.25 | **-34.32** | -53.7 / -36.1 / -9.2 | -100.0 MW | +0.0 MW |
| **VIC1** | -44.23 | **-37.68** | -52.5 / -37.9 / -22.1 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-18 15:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `2542` (`v3`: 825 · `v4`: 1516 · `v5`: 201)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,183,815.26` vs AEMO Baseline `A$974,688.53` (**+209,126.74**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,165,300.83` vs AEMO Baseline `A$955,721.62` (**+209,579.21**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$30,841.52` vs AEMO Baseline `A$35,675.90` (**-4,834.37**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,181,801.60` (`356.1 MWh`) vs AEMO Baseline `A$973,415.47` (`494.2 MWh`) (**+208,386.12**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 16.33 | 11.36 | -30.4% |
| QLD1 | 14.39 | 10.53 | -26.8% |
| SA1 | 42.12 | 35.47 | -15.8% |
| TAS1 | 15.58 | 12.09 | -22.4% |
| VIC1 | 15.62 | 12.62 | -19.2% |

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
