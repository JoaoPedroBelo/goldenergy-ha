# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.2] - 2026-12-28

### Fixed

- Entering a new password after a login failure set the integration up twice in
  a row; it now reloads once.

## [0.2.1] - 2026-12-18

### Fixed

- The billing account number is no longer written to the Home Assistant log, so
  a log pasted into a bug report does not carry it. Logs from older versions may
  still have it: remove it before sharing them.

## [0.2.0] - 2026-10-09

### Added

- `goldenergy.submit_reading` action: communicates a meter reading to Goldenergy
  (gas, or one value per register for electricity), for today or yesterday, by
  hand or from an automation.
  - Checked before sending: the energy must be tracked, one value per meter
    register, and never below the last registered reading.
  - Goldenergy's refusals surface as Home Assistant errors with its own reason;
    above-average consumption asks to resend with `confirm_above_average`.
  - A successful submission refreshes the entry so the new reading shows up.

## [0.1.0] - 2026-10-09

### Added

- Config flow: customer number/NIF + password, billing-account picker, and a
  choice of gas, electricity or both (only energies the account supplies can be
  enabled). Re-authentication flow.
- Options flow: switch either energy on or off, and set the gas conversion factor
  (kWh/m³). Switching an energy off removes its entities.
- Login through the captcha-free `/api/user-auth/token` endpoint, once per poll.
- Per-energy sensors: meter index, consumption since the previous reading, last
  reading date; gas also in kWh.
- Account sensors: next reading date, balance, last invoice total and due date,
  amount due, billed over the last 12 months; invoice-pending and availability
  binary sensors.
- Long-term statistics: gas volume (m³), gas energy (kWh, derived from volume),
  electricity (kWh), and invoiced cost — readings spread over the days they cover.
- Referral programme: referral code (with its shareable link and earnings) and
  friends referred.
- Contract start date; direct-debit and electronic-invoice binary sensors.
- Supply details as diagnostic sensors: gas CUI and tier, meter serial number
  (with meter number, digits, smart-meter flag) and active campaigns per energy.
- Twice-daily polling (02:00 / 14:00).
- English and Portuguese translations.
- Statistics metadata in the shape of the running core: `mean_type` and
  `unit_class` on cores that declare them (required from Home Assistant
  2026.11), `has_mean` on older ones.

### Known gaps

- Invoice fields and all electricity payloads are coded from the customer area's
  front-end code; the account used to map the API was new and gas-only.
