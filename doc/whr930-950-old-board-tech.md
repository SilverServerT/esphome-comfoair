# WHR 930/950 (old/legacy board) – technical changes vs upstream comfoair

## Scope / tested hardware

- Unit: StorkAir / J.E. StorkAir WHR 950 (old/legacy board, hardwired 3-position switch, no CC-Ease panel observed). WHR 930-family legacy RS232 protocol.
- Bridge: ESP32 (ESPHome) over RS232, 9600 8N1.
- Upstream component: `wichers/esphome-comfoair` (ESPHome ComfoAir component).
- This fork: `SilverServerT/esphome-comfoair`, branch `fix-whr-short-responses` (dev).

This document records only changes/observations needed to make this old board readable and controllable. It is based on observed protocol behavior from this installation (Dec 2026).

## 1) Short response frames (parser compatibility)

**Problem:** The old board returns valid but shorter payloads than the upstream parser required, so responses were discarded (bridge looked “online” but HA saw stale/static values).

| Response | Meaning | Old-board payload observed | Upstream minimum (before) |
|---|---|---:|---:|
| `0xCA` | Delay timers | 7 bytes | 8 |
| `0xCE` | Ventilation level/settings | 10 bytes | 12 |
| `0xD2` | Temperatures | 6 bytes | 9 |
| `0xD6` | Unit status | 4 bytes | 11 |
| `0xDE` | Operating hours | 17 bytes | 20 |

**Change (fork):** Accept the shorter legacy-board responses and treat omitted trailing fields as optional.

- `0xCE` (ventilation level): accept >= 9 bytes. Decode current level from byte 8 (present in 10-byte response). Decode `supply_fan_active` only when byte 9 exists. Decode high-level calibration values only when bytes 10/11 exist. Mark complete fan-level calibration unavailable when optional high-level fields are missing.
- `0xCA`: accept 7 bytes; read kitchen-hood delay only when present.
- `0xD2`: accept 6-byte core temperature frame; read optional EWT/reheating/kitchen-hood temps only when present.
- `0xD6`: accept 4-byte core status (preheating present, bypass present, unit type, unit size); capability/active-program fields optional.
- `0xDE`: accept 17 bytes; read final high-level operating-hour triplet only when present.

**Effect:** Valid WHR readbacks are no longer discarded; HA sees actual level/temps/status.

## 2) `0xCE` layout observed on this old board (10-byte)

Observed 10-byte `0xCE` data (example): `50 50 50 50 50 50 50 50 01 01` (cs=0x07).

Interpreted as:
- bytes 0-2: exhaust fan % (absent/low/medium)
- bytes 3-5: supply fan % (absent/low/medium)
- bytes 6-7: current exhaust/supply fan % (actual)
- byte 8: active level byte (0x01 observed after WHR power cycle = level 0/quiet; 0x02 observed earlier = level 1)
- byte 9: supply fan active

No “high” calibration bytes are present in the 10-byte response on this board.

## 3) RS232 mode command (`0x9B`) exposed

**Change (fork):** Added `set_rs232_mode(uint8_t mode)` which sends `CMD_SET_RS232_MODE` (0x9B) with one byte. Rejects `mode > 4 || mode == 2` as invalid request in this helper (see code).

| Mode | Meaning (protocol/reference) |
|---:|---|
| 0 | End PC-master mode; return to panel-active mode 2 |
| 1 | PC only (acknowledged; observed ignored on some units) |
| 2 | CC-Ease/CC-Luxe panel active |
| 3 | PC Master (exclusive control) |
| 4 | PC log mode |

**Important (this installation):** The arbiter on this old board is the hardwired 3-position step-switch (L1/L2/L3), not a CC-Ease panel. `0x9B` mode 0 and mode 3 were both tested; mode 3 did **not** override the physical switch and behaved the same for control purposes here. Do not assume mode 3 defeats the hardwired switch. The command is still useful for boards/panels where RS232 priority applies.

## 4) Fan-percentage control limitation on this board (and workaround)

**Upstream behavior:** `set_fan_percentages(new_low, new_medium, new_high)` (0xCF, 9 data bytes: exhaust absent/low/med/high + supply absent/low/med/high + unknown) is gated by `fan_levels_valid()`. `fan_levels_valid()` requires `has_high_levels` (needs `msg_length_u8 >= 12` for 0xCE) and non-zero/consistent level values. Because this board reports 10-byte `0xCE` (no high bytes), `fan_levels_valid()` is false and the component refuses to send 0xCF (“Fan levels not yet known or incomplete”).

**Workaround used (YAML/HA side, proven):** Rewrite the stored `0xCF` level table via raw UART write (`uart.write`). The unit ACKs 9-byte `0xCF` frames and the table takes effect (confirmed by 0xCE readback and real fan speed/RPM/power changes).

- Confirmed accepted: 15/35/55 (`0F 23 37 ...`) and 35/55/70 and 80/80/80.
- An invalid all-identical absent/low pattern was mangled by the unit (observed), so use sane distinct values.
- The written `0xCF` table **did not survive a WHR power cycle** (reverted to factory-ish values after reboot, e.g. `1E 32 37 0F 23 37`). Re-apply after power loss.

**Also observed:** `0x99` level-set is ACKed but the physical 3-position switch owns the active level on this board; `0x99` did not override it.

## 5) What actually works on this installation

- Reading: fixed by short-frame parser (above).
- Control: select HA “profile” by rewriting the `0xCF` table for all slots so the active switch position yields the desired speed (profile selector sending 9-byte `0xCF` frames). Real speed changes confirmed (e.g. 35%/35% ~20W, 80%/80% ~104W; 15%/15% ~8W).
- Physical 3-step switch remains the level selector; table rewrite changes what each level means. Table is volatile across WHR power cycle.

## 6) Files/commits (this fork)

- `components/comfoair/comfoair.h` – short-frame acceptance + `set_rs232_mode()`.
- `doc/whr930-950-legacy-board.md` – integration notes.
- Key commits on `fix-whr-short-responses`: 4066a14, 3d74fd9, 362b3c5, bf9cdc4, e4849ce.

## Safety / limitations

- Do not treat `07 F3` ACK alone as success; confirm by `0xCE` readback / actual fan telemetry.
- Do not assume `0x9B` mode 3 overrides a hardwired step switch.
- `0xCF` table writes may be volatile on power loss; re-apply as needed.
- Component-native `set_fan_percentages()` needs a fork-side adjustment for 10-byte `0xCE` boards (separate change, not applied here).
