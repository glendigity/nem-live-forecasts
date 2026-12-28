# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

![NEM PricePredict Live Performance](assets/live-performance.png)

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-29T02:15:00+11:00`
- **Published (Sydney):** `2026-12-29T02:07:10.559530+11:00` (**`+170s`** before interval start)
- **SHA-256 Digest:** `526ce74fcf8c428ae44e461e0ee643fa71430fa3a1dfe40460bf4d11662fadbe`
- **DigiCert Timestamp Proof:** `receipts/20261229/seal-20261229-0215.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 140.38 | **126.37** | 111.4 / 127.4 / 139.1 | +0.0 MW | +0.0 MW |
| **QLD1** | 130.87 | **131.41** | 119.0 / 131.4 / 143.8 | +0.0 MW | +0.0 MW |
| **SA1** | -5.17 | **-6.46** | -11.5 / -6.3 / -1.9 | +0.0 MW | +0.0 MW |
| **TAS1** | 107.36 | **114.37** | 95.2 / 112.7 / 139.6 | +0.0 MW | -100.0 MW |
| **VIC1** | 116.56 | **275.18** | 118.3 / 229.1 / 552.6 | +0.0 MW | -100.0 MW |

---

## Live Settled Performance (Continuous Real AEMO 10-Band NEMDE Track Record)

- **Last updated (Sydney):** `2026-12-29 02:04 AEDT`
- **Active schema:** `nem-pricepredict-seal-v5` (`NEM PricePredict v5 Unified Rolling`, `aemo-10band-nemde-move1-efcas`)
- **Continuity note:** `v4 → v5` carries SoC forward continuously (0 reset); the historical `v3 → v4` cutover on `2026-12-11 08:50 AEDT` reset both arms to `500 MWh` (`−A$3,345` net mark adjustment when reconciled chronologically via `paired/inventory_ledger.py`).
- **Settled pre-outcome 10-band intervals:** `5410` (`v3`: 825 · `v4`: 1516 · `v5`: 3069)
- **Cumulative Gross Cashflow:** NEM PricePredict `A$2,189,141.24` vs AEMO Baseline `A$1,812,922.95` (**+376,218.30**)
- **Cumulative Net (after A$1/MWh slippage):** NEM PricePredict `A$2,149,424.72` vs AEMO Baseline `A$1,775,616.63` (**+373,808.09**)
- **10-Service FCAS Co-Opt Net (25% Market Depth):** NEM PricePredict `A$52,075.06` vs AEMO Baseline `A$59,355.24` (**-7,280.18**)
- **Mark-to-Market Net P&L (Energy + FCAS + SoC inventory):** NEM PricePredict `A$2,155,507.95` (`24.2 MWh`) vs AEMO Baseline `A$1,795,370.88` (`85.5 MWh`) (**+360,137.07**)
- **Archived pre-10-band (`v1`/`v2`) intervals (not pooled above):** `284`

| Region | AEMO P5MIN MAE (A$/MWh) | NEM PricePredict MAE (A$/MWh) | Error Reduction |
|---|---:|---:|---:|
| NSW1 | 12.31 | 9.34 | -24.2% |
| QLD1 | 10.51 | 7.93 | -24.5% |
| SA1 | 28.01 | 22.55 | -19.5% |
| TAS1 | 18.59 | 12.94 | -30.4% |
| VIC1 | 22.08 | 15.90 | -28.0% |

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
