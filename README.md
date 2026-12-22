# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-22T18:50:00+11:00`
- **Published (Sydney):** `2026-12-22T18:42:10.006079+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `fae4c18562430bde9815ded345012e2b59a670cd7228e60018c6ca1ddba46bef`
- **DigiCert Timestamp Proof:** `receipts/20261222/seal-20261222-1850.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 108.75 | **114.37** | 101.7 / 114.2 / 127.8 | +0.0 MW | +0.0 MW |
| **QLD1** | 93.11 | **100.76** | 91.3 / 100.2 / 111.8 | +0.0 MW | +0.0 MW |
| **SA1** | -7.56 | **-5.63** | -10.1 / -6.2 / 1.0 | -100.0 MW | +0.0 MW |
| **TAS1** | 73.05 | **75.28** | 53.5 / 76.6 / 92.4 | +0.0 MW | +0.0 MW |
| **VIC1** | -6.21 | **515.05** | 19.3 / 294.5 / 1439.2 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-22 18:34 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `3686` (`v3`: 825 · `v4`: 1516 · `v5`: 1345)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$1,640,947.73` vs AEMO Baseline `A$1,362,343.15` (**+278,604.58**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$1,613,383.50` vs AEMO Baseline `A$1,334,770.67` (**+278,612.83**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$42,027.30` vs AEMO Baseline `A$48,019.10` (**-5,991.80**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$1,694,755.95` (`804.7 MWh`) vs AEMO Baseline `A$1,411,771.76` (`733.1 MWh`) (**+282,984.20**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 14.12 | 10.23 | -27.5% |
| QLD1 | 12.08 | 8.98 | -25.7% |
| SA1 | 35.33 | 29.13 | -17.5% |
| TAS1 | 17.65 | 13.67 | -22.5% |
| VIC1 | 22.35 | 16.35 | -26.8% |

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
