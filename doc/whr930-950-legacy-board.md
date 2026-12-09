# WHR930/WHR950 legacy-board integration notes

## Scope

This document records the work needed to control an older StorkAir/J.E. WHR930/WHR950-style unit through its legacy RS232 PC interface using ESPHome and the `esphome-comfoair` component.

Test setup:

- ESP32 bridge: `esp32-sensor-bridge`
- UART: 9600 baud, 8 data bits, no parity, 1 stop bit
- ESPHome component: this fork
- Unit interface: legacy ComfoAir serial protocol
- Home Assistant entity: `climate.blproxyesp_whr_950`

The unit is not a Q/E-series CAN or Modbus device. It uses the older ComfoAir serial protocol.

## Original symptoms

After a Home Assistant/bridge restart:

- Communication appeared online.
- `response_age` continued to reset.
- Fan telemetry stayed at 50% / approximately 1644 and 1586 RPM.
- The custom profile selector changed locally but did not change the unit.
- Climate control reported an old or static fan state.
- The unit returned Low after a High command.

The important distinction is that network/API communication was healthy, but valid WHR protocol readbacks were being discarded.

## Protocol evidence

The bridge logged short responses from the older board:

| Response | Meaning | Older-board payload |
|---|---|---:|
| `0xCA` | Delay timers | 7 bytes |
| `0xCE` | Ventilation level/settings | 10 bytes |
| `0xD2` | Temperatures | 6 bytes |
| `0xD6` | Unit status | 4 bytes |
| `0xDE` | Operating hours | 17 bytes |

The upstream parser originally required longer payloads:

- `0xCA`: 8
- `0xCE`: 12
- `0xD2`: 9
- `0xD6`: 11
- `0xDE`: 20

As a result, messages such as this were discarded:

```text
Ignoring response 0xCE with 10 data bytes, need 12
```

The bridge could therefore be communicating successfully while Home Assistant saw stale or unknown values.

## Parser changes

The fork accepts the shorter legacy-board responses and treats omitted fields as optional.

### Ventilation level: `0xCE`

The current level is byte 8, which exists in the 10-byte response. The parser now:

- Accepts payloads of at least 9 bytes.
- Decodes current level from byte 8.
- Decodes supply-fan-active only when byte 9 exists.
- Decodes high-level calibration values only when bytes 10 and 11 exist.
- Marks complete fan-level calibration unavailable when those optional high-level fields are missing.

Level mapping:

| Device value | Meaning |
|---:|---|
| 0 | Auto |
| 1 | Absent / Quiet |
| 2 | Low |
| 3 | Medium |
| 4 | High |

### Delay timers: `0xCA`

The kitchen-hood delay byte is optional. The parser accepts seven bytes and only reads the eighth field when present.

### Temperatures: `0xD2`

The older board returns the comfort temperature, four air temperatures, and the sensor-status byte. Optional EWT, reheating, and kitchen-hood temperature bytes are read only when present.

### Unit status: `0xD6`

The older board may return only the four core status fields:

- preheating present
- bypass present
- unit type
- unit size

Capability and active-program fields are optional.

### Operating hours: `0xDE`

The older board may omit the high-level operating-hour triplet. The parser accepts the shorter response and only reads those final fields when present.

## Control command

The serial command for selecting a ventilation level is:

```text
Command: 0x00 0x99
Payload: one byte
```

Payload values are 0 through 4 as documented above. A `07 F3` response is only an acknowledgement that the serial command was received; the authoritative result is the subsequent `0xCE` readback.

Observed diagnostic sequence:

```text
Setting level to: 4
TX set-level payload=0x04
RX ACK 07 F3
RX response command=0xCE length=10
Ventilation level >> 1
Fan Mode: LOW
```

This proves the ESP32 sent the High command and received an ACK, but the unit still reported Low. That points to an active unit-side override or control-priority mode, not a Home Assistant UI problem.

## RS232 control priority

The unit supports command `0x9B` to select the RS232 control mode:

| Mode | Meaning |
|---:|---|
| 0 | End PC-master mode; returns to panel-active mode 2 |
| 1 | PC only; acknowledged but observed to be ignored |
| 2 | CC-Ease/CC-Luxe panel active |
| 3 | PC Master; wall panel goes dark |
| 4 | PC log mode |

Mode 3 is **not** a wall-panel override. It gives the ESP/PC master exclusive control.

The desired behavior is implemented with a `Wall panel` switch:

- Switch ON: send mode 0, keeping the physical panel active.
- Switch OFF: send mode 3, giving Home Assistant exclusive control.
- The selected mode is applied after boot and periodically because a power cut can return the unit to mode 2.

This behavior is based on the `hpralfi/comfoair-esp32` reference implementation and its PC-master documentation.

## ESPHome configuration guidance

The configuration should:

1. Pin the external component to an immutable fork commit.
2. Expose `ventilation_level`.
3. Use the component climate control for levels.
4. Avoid optimistic raw UART profile packets.
5. Keep the manual profile selector as a wrapper around `climate.control`.
6. Apply RS232 mode using the `Wall panel` switch.
7. Keep temporary UART tracing disabled after diagnosis.

Example source pin:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/SilverServerT/esphome-comfoair
      ref: bf9cdc4932116e60254f0e1353a672db2e857118
    refresh: never
    components: [comfoair]
```

The commit should be updated if later parser or RS232-mode fixes are added.

## Diagnostic procedure

When testing control:

1. Confirm `Ventilation communication` is ON.
2. Confirm `Ventilation response age` repeatedly resets below the timeout.
3. Set the manual profile to High.
4. Look for:
   - `Setting level to: 4`
   - TX payload `0x04`
   - ACK `07 F3`
   - `0xCE` response
   - `Ventilation level >> 3`
5. If the readback remains Low, check the physical panel, RF controls, schedules, and RS232 mode.
6. Treat the `0xCE` readback—not the optimistic selector state—as the actual unit state.

Temporary tracing can use `VERY_VERBOSE` logging and UART direction `BOTH`, but normal operation should return to `INFO` logging.

## Current limitation

The short-response parser fix makes the old board readable and exposes its actual level. It does not force the unit to accept a level if another controller or priority input immediately overrides it. The RS232 mode switch is therefore required when Home Assistant must be the exclusive controller.
