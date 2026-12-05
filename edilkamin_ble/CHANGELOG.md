# Changelog

## 1.3.2.8 (fork Cedric-ruiu)

### Added

- Sensors from the stove's own counters, read at start and every 15 polls:
  **Hours to Service** (countdown to the yearly service, 0x02ED),
  **Operating Hours** (total, with hours per power level P1-P5 as
  attributes, 0x0335-0x0339) and **Ignitions** (0x0334).
- **Stove Probe Temperature** (diagnostic): the stove's own room probe
  (0x02B2), read on every poll. Room Temperature shows the probe actually in
  use (remote control, external temperature or this one).
- TECHNICAL.md: room temperature sources and the shared memory map.

## 1.3.2.7 (fork Cedric-ruiu)

### Added

- `external_room_temperature` option (off by default, experimental): an
  "External Room Temperature" number. Its value (5-35 °C) is written on each
  poll to register 0x0269, where the remote control writes its reading.
  Writes stop 10 minutes after the last value from Home Assistant; the stove
  then falls back to the remote or its own probe (about 20 minutes later).

## 1.3.2.6 (fork Cedric-ruiu)

### Changed

- Register scan narrowed to the registers that carry room temperatures,
  located with the shared memory map of the official Edilkamin Service app:
  stove NTC probes, wireless probes, remote control (radio interface),
  devices present, temperature offsets, room input setting. A full sweep
  now takes 4 polls.

### Fixed

- A D-Bus EOFError while disconnecting (the stove dropped the link at the
  same moment) no longer escapes the main loop.

## 1.3.2.5 (fork Cedric-ruiu)

### Added

- `register_scan` option (off by default): read-only sweep of the radio
  module identity, the machine status and exchange areas (0x02E0-0x0333) and
  the settings around the target temperature, 16 per poll. Values are attributes of Bluetooth
  Status and every change is logged. Used to find where the remote control's
  room temperature lands.

## 1.3.2.4 (fork Cedric-ruiu)

### Fixed

- Pellet Supply now reports the pellet reserve, read from bit 2 of the warning
  flags (2/244), confirmed on an Evia 2. The previous register (5/46) never
  changed. Its attribute `reserve_minutes_left` counts down the 15 minutes
  the stove keeps burning before it stops on its own, without an alarm.

### Removed

- Register probes that turned out irrelevant (0x04D5, 0x0444, 2/245, 2/229,
  5/46). Power Command keeps the raw warning flags and countdown as
  attributes.

## 1.3.2.3 (fork Cedric-ruiu)

### Fixed

- Standby Mode read from the high byte of its register (a stove with standby
  enabled reads (1, 255)); it showed "off" while standby was on.

### Added

- More register probes for the pellet reserve warning: both words of the
  warning flags (2/244, 2/245) and the stove status register (2/229).

## 1.3.2.2 (fork Cedric-ruiu)

### Added

- "Power Command" binary sensor: the on/off order the stove holds
  (register 0x031C). It stays on while the stove waits in standby, which the
  phase alone cannot tell from "switched off". The climate action is now
  `idle` in that case instead of `off`.
- Register probes, published as attributes of that sensor and logged when
  they change: candidates for the pellet reserve warning (0x04D5, 2/236) and
  the standby setting (0x0444), next to the values already read (5/46, 5/44).
  To be matched against the stove's real state before relying on them.

## 1.3.2.1 (fork Cedric-ruiu)

### Added

- `idle_disconnect` option: release the stove's single Bluetooth connection
  after each status read, so the remote control can send the room
  temperature in between. Commands reconnect on demand (3 attempts, 5 s
  apart). Recommended with `poll_interval: 120`. Off by default.

## 1.3.2

Security and robustness release, from a security review (secret scan,
dependency and image vulnerability scans, static analysis, code review).

### Fixed

- A malformed MQTT message on a command topic (e.g. invalid UTF-8) could stop
  the add-on's MQTT handling until restart. Every message is now handled
  in isolation and can no longer affect the others.
- Unexpected command values are now ignored (and logged) instead of mapped to a
  default. Previously an unknown preset set P1, an unknown fan mode set Auto,
  and any switch payload other than `ON`, such as `true` or `1`, switched
  *off*. Non-finite temperatures (`nan`, `inf`) are rejected.
- The unused `tempio` tool from the base image is removed. It was the source of
  all vulnerability findings in an image scan; the add-on never runs it.

## 1.3.1

First public release.

### Features

- Local control of Edilkamin pellet stoves with "The Mind" module over
  Bluetooth Low Energy: no cloud account, no app.
- Home Assistant entities through MQTT discovery: a climate entity (on/off,
  target temperature, P1–P5 presets, fan speed), room and exhaust temperature
  with long-term statistics, operating phase, alarm (with code and
  description), pellet supply, and settings switches.
- Stove phase decoded as the official Edilkamin app does it: operational phase
  plus ignition sub-phase.
- All 25 Edilkamin alarm codes, with descriptions.

### Setup

- With the Mosquitto broker add-on no MQTT settings are needed: the broker
  address and login come from the Home Assistant Supervisor. A rejected login
  is explained in the log, with what to change.

### Pairing and connection

- Pairing is handled entirely by the add-on: a BlueZ pairing agent approves
  "Just Works" pairing for the configured stove only.
- **Pair Stove** button and **Bluetooth Status** sensor in Home Assistant.
- Automatic re-pairing when the stove discards its keys, which it does on its
  own from time to time.
- Per-device 20 s LE supervision timeout through the kernel management API.
  The Linux default of 420 ms cannot hold a link at a typical stove distance.
- Exponential reconnect backoff. Short reconnects keep the last values, and
  entities are only marked unavailable after 3 minutes without contact.

### Robustness

- Commands and polling are serialised over the single BLE link, and responses
  are checked against the request that produced them.
- Retained MQTT commands are ignored and cleared, so they cannot switch the
  stove off on every start.
- MQTT Last Will on a separate add-on availability topic, so the pairing
  controls stay usable while the stove is unreachable.
