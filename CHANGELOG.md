# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of CTC (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-27

### Added

- First version: CTC heat pumps over local Modbus TCP (BMS interface of the
  display): temperatures, pressures, statuses, compressor, defrost and alarm
  flags, energy counters as plain values.
- Control through the volatile 1000 block, written again every minute:
  heating circuit 1 mode, hot water mode, room setpoint of circuit 1, behind
  "Allow the commands" (off by default); "Heating off" always available,
  kept in `/data` and written again at start.
- "Test the connection" and "Give control back to the heat pump" buttons.
- A setpoint or mode held by Gladys ends after 24 hours or when the setting
  is changed at the panel; the heating off ends only by a click with the
  option, the panel (two readings in a row) or removing the address; the
  configuration is read again until Gladys answers.

[Unreleased]: https://github.com/LM1LC3N7/gladys-ctc/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-ctc/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-ctc/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-ctc/releases/tag/v0.1.1
