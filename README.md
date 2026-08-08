# ESP8266 Gate Access Controller

Networked controller for a residential sliding gate, built on an ESP8266 with
relay actuation and limit-switch position feedback. Runs locally on ESPHome and
integrates with Home Assistant for app, voice, and automation control.

Originally built against the Blynk cloud platform, then migrated to a
self-hosted ESPHome stack to remove the third-party service dependency and
reduce control latency.

---

## Why

The gate's stock controller offered a handheld RF remote and nothing else — no
position feedback, no remote access, no automation hooks. This project adds a
local network control layer on top of the existing motor controller without
modifying or replacing it.

Design constraints:

- **Non-destructive.** The original RF remote continues to work. The ESP8266
  drives the same dry-contact input the remote receiver does.
- **No cloud dependency.** Control must survive an internet outage.
- **Real position state.** The gate reports *actual* open/closed state from a
  physical switch, not an assumed state based on the last command sent.

---

## Hardware

| Component | Detail |
|---|---|
| MCU | ESP8266 (Wemos D1 Mini) |
| Actuation | Single-channel relay module, GPIO5 (D1) |
| Position feedback | Magnetic reed / limit switch, GPIO4 (D2) |
| Enclosure | 3D-printed, PETG |

### Wiring notes

**Relay → gate controller.** The relay is wired **NO + COM** into the gate
controller's trigger input, so a relay failure or power loss leaves the circuit
open and the gate untriggered. A momentary pulse (500 ms) emulates a remote
button press.

**Limit switch → GPIO4.** Switch is wired to GND and read with the ESP8266's
**internal pull-up**, so the pin idles HIGH and reads LOW when the gate reaches
the closed position. No external resistor required. Debounced at **50 ms** in
firmware to reject contact bounce and mechanical vibration from the motor.

```
ESP8266 (D1 Mini)
   GPIO5 (D1) ──── IN   [Relay module] ──── NO ──┐
                                          COM ───┼── Gate controller trigger
   GPIO4 (D2) ──── Limit switch ──── GND         │
   3V3 / GND  ──── Relay VCC / GND               │
```

---

## Firmware

See [`gate-controller.yaml`](gate-controller.yaml). Deployed with:

```bash
esphome run gate-controller.yaml
```

Secrets (WiFi credentials, API key, OTA password) live in `secrets.yaml`, which
is gitignored. See `secrets.yaml.example`.

---

## Migration from Blynk

The first working version used the Blynk cloud platform. It worked, but:

- Every gate operation made a round trip to an external server.
- Control failed entirely during internet outages, even though the phone and
  the gate were on the same LAN.
- The free tier imposed device and datastream limits that constrained further
  expansion.

Migrating to ESPHome moved control fully onto the local network and brought the
device into Home Assistant's automation engine, entity model, and access
control rather than a separate app.

---

## Roadmap

- [ ] **BLE proximity auto-unlock.** Prototyped ESP32-based detection of a known
      phone MAC to trigger the gate on approach. Shelved in current form:
      modern iOS and Android randomize BLE MAC addresses, so a phone cannot be
      reliably identified this way. Next approach is a dedicated fixed-MAC BLE
      beacon in the vehicle rather than the phone itself.
- [ ] Second limit switch for a true open-position reading.
- [ ] Obstruction detection via motor current sensing.

---

## Repository layout

```
├── gate-controller.yaml       ESPHome device configuration
├── secrets.yaml.example       Template for local secrets
├── docs/
│   └── wiring.md              Detailed wiring and terminal reference
└── README.md
```

## License

MIT
