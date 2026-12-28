# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-28T21:55:00+11:00`
- **Published (Sydney):** `2026-12-28T21:47:11.730986+11:00` (**`+169s`** before interval start)
- **SHA-256 Digest:** `8f22a28c4c887b4f887dca629e84b8e0bb94eadf805fdb957dae27806f2e8867`
- **DigiCert Timestamp Proof:** `receipts/20261228/seal-20261228-2155.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 169.97 | **153.31** | 135.3 / 153.5 / 171.0 | +0.0 MW | +100.0 MW |
| **QLD1** | 168.51 | **171.29** | 152.3 / 170.4 / 192.6 | +100.0 MW | +0.0 MW |
| **SA1** | 166.05 | **167.39** | 146.3 / 166.2 / 192.1 | +0.0 MW | +0.0 MW |
| **TAS1** | 150.28 | **133.20** | 115.0 / 134.0 / 149.3 | +0.0 MW | +100.0 MW |
| **VIC1** | 170.50 | **166.69** | 146.7 / 165.9 / 189.1 | +100.0 MW | +0.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-28 21:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5356` (`v3`: 825 · `v4`: 1516 · `v5`: 3015)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,138,151.98` vs AEMO Baseline `A$1,758,056.08` (**+380,095.91**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,098,931.10` vs AEMO Baseline `A$1,721,199.76` (**+377,731.34**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$51,997.02` vs AEMO Baseline `A$59,167.23` (**-7,170.21**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,143,746.10` (`428.0 MWh`) vs AEMO Baseline `A$1,781,671.49` (`506.7 MWh`) (**+362,074.61**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.35 | 9.38 | -24.1% |
| QLD1 | 10.54 | 7.95 | -24.6% |
| SA1 | 28.12 | 22.68 | -19.4% |
| TAS1 | 18.62 | 12.97 | -30.3% |
| VIC1 | 22.11 | 15.93 | -28.0% |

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
