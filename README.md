# NEM PricePredict

Automated, strictly pre-outcome 5-minute wholesale price forecasts across all 5 Australian NEM regions (`NSW1`, `QLD1`, `SA1`, `TAS1`, `VIC1`), benchmarked live against AEMO pre-dispatch on a standard `100 MW / 200 MWh` battery per region.

Every forecast is published **~3 minutes before the 5-minute dispatch interval begins** and independently timestamped via both **GitHub commit history** and a **DigiCert RFC-3161 cryptographic timestamp (`.tsr`)**.

## Next 5-Minute Dispatch Interval (Live Pre-Outcome)

- **Interval Ending (Sydney):** `2026-12-06T21:50:00+11:00`
- **Published (Sydney):** `2026-12-06T21:42:07.213332+11:00` (**`+173s`** before interval start)
- **SHA-256 Digest:** `d9d0b9b5119c51350fdc7bd908202f4a18d6426e6f2070e9ae41bc501bd33230`
- **DigiCert Timestamp Proof:** `receipts/20261206/seal-20261206-2150.tsr`

| Region | AEMO P5MIN (A$/MWh) | NEM PricePredict (A$/MWh) | 10% / 50% / 90% Range | Benchmark Dispatch (MW) | AEMO Baseline (MW) |
|---|---:|---:|---|---:|---:|
| **NSW1** | 161.87 | **150.91** | 137.2 / 151.2 / 164.5 | +100.0 MW | +100.0 MW |
| **QLD1** | 136.85 | **139.34** | 126.8 / 139.5 / 151.8 | +100.0 MW | +100.0 MW |
| **SA1** | 87.03 | **84.58** | 69.6 / 84.5 / 99.9 | +100.0 MW | +0.0 MW |
| **TAS1** | 243.93 | **125.79** | 72.1 / 123.3 / 185.9 | +100.0 MW | +100.0 MW |
| **VIC1** | 262.39 | **137.62** | 87.4 / 133.0 / 200.0 | +100.0 MW | +100.0 MW |

---

_Awaiting first settled pre-outcome intervals._

---

## Independent Verification

Every 5-minute JSON receipt in `receipts/` is paired with a signed DigiCert RFC-3161 `.tsr` proof. Verify any interval offline:
```bash
openssl ts -reply -in receipts/YYYYMMDD/seal-YYYYMMDD-HHMM.tsr -text | grep -E 'Time stamp|Message data'
```

## Methodology & Shadow-Mode Pilots

- **Public data only:** Uses strictly pre-gate-closure NEMWEB public feeds (`DispatchIS`, `DispatchSCADA`, `P5MIN`, `PredispatchIS`; unit-confidential constraint rows excluded).
- **Apples-to-apples benchmark:** Both strategies control an identical `100 MW / 200 MWh` battery (85% round-trip efficiency, `A$10/MWh` discharge wear, `A$1/MWh` slippage) with zero manual overrides.
- **Automated settlement:** Settled every 30 minutes against official `DispatchIS` actuals. Only strictly pre-outcome intervals count toward the scorecard.
- **30-day shadow-mode pilots:** Interested in benchmarking this engine against your incumbent autobidder on your own BESS or VPP asset specs? Open an issue or reach out directly.
