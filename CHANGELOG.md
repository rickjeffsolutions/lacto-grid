# CHANGELOG

All notable changes to LactoGrid Enterprise will be documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a regression introduced in 2.4.0 where CO2 offgassing thresholds weren't being applied correctly to kvass vessels with headspace volumes under 15L — this was causing false HACCP alerts and at least two customers emailed me about it (#1337)
- Patched the FDA batch traceability export so the lot number formatting actually matches the 21 CFR Part 11 template instead of our internal one (embarrassing, sorry)
- Performance improvements

---

## [2.4.0] - 2026-05-11

- Rewrote the pH drift detection algorithm to account for temperature-compensated readings from Atlas Scientific probes; the old approach was basically just wrong for anything above 28°C which is most active lacto environments (#892)
- Added multi-vessel correlation view so you can finally see all your kimchi tanks on one screen without clicking around — took way longer than it should have because of how the telemetry buffer was structured internally
- HACCP documentation module now auto-generates CCP deviation reports with timestamps pulled directly from sensor events rather than requiring manual entry (#441)
- Minor fixes

---

## [2.3.2] - 2025-12-03

- Emergency patch for the CO2 pressure spike false-positives that were hitting sauerkraut operations during rapid temperature drops — turned out the rolling average window was too short and would freak out on normal brine convection cycles (#889)
- Improved sensor reconnect logic so a dropped Modbus connection doesn't wipe the in-progress batch record anymore

---

## [2.2.0] - 2025-09-17

- First real pass at HACCP plan templating — you can now define your critical control points once and have LactoGrid auto-populate the monitoring logs from live telemetry instead of keeping a separate spreadsheet like an animal
- Added support for the Sensorex CS150TC pH sensor family, which apparently half the industrial pickle operations in the midwest are using (#801)
- Batch traceability reports now include fermentation curve graphs as embedded SVGs, mostly because a potential enterprise customer asked for it and it was actually not that hard to add
- Performance improvements and some internal refactoring nobody will notice