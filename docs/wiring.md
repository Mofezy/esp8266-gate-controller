# Wiring reference

## Pin assignment

| ESP8266 pin | Silkscreen | Function | Mode |
|---|---|---|---|
| GPIO5 | D1 | Relay module IN | Output |
| GPIO4 | D2 | Limit switch | Input, internal pull-up |
| 3V3 | 3V3 | Relay VCC | — |
| GND | GND | Relay GND, switch return | — |

## Relay to gate controller

Wired **NO (normally open) + COM**. The relay contacts sit across the gate
controller's dry-contact trigger input, in parallel with the existing RF
receiver output. This means:

- The original handheld remote continues to work unmodified.
- A relay failure, firmware crash, or power loss leaves the circuit open, so
  the gate is never spuriously triggered.

Actuation is a **500 ms momentary pulse**, matching the behaviour of a physical
remote button press. The gate controller handles direction logic internally —
the same pulse opens, stops, and closes depending on current state.

## Limit switch

The switch is wired between GPIO4 and GND and read using the ESP8266's internal
pull-up resistor, so no external resistor is needed:

- Gate **not** closed → switch open → pin floats HIGH via pull-up
- Gate closed → switch closed → pin pulled LOW

The firmware inverts this reading so `true` means closed. Both edges are
debounced at 50 ms to reject contact bounce and the mechanical vibration the
gate motor transmits through the rail.

## Power

The relay module draws more current than the ESP8266's regulator can supply
comfortably under WiFi transmit load. Power the relay from a separate 5V supply
with a common ground rather than from the D1 Mini's 3V3 rail if you see
brownouts or WiFi dropouts during actuation.
