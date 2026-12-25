# Renault

## Renault 5 E-Tech (52 kWh, 110 kW / 150 hp)

Profile: `r5_etech.json`.

Derived from a 2026 Renault 5 E-Tech with the 52 kWh battery (92 cells in
series), with an ELM327-compatible BLE adapter. The two ECUs read here
use 29-bit CAN identifiers at 500 kbit/s (`ATSP7`, priority byte `18`) and
answer UDS service `22` in the default session, so no `1003` and no keep-alive
command are needed.

The battery decodings start from the
[OBDb Renault R 5 E-Tech](https://github.com/OBDb/Renault-R-5-E-Tech) signal
set and from [CanZE](https://github.com/fesch/CanZE) (the battery management
system uses the same `90xx` / `91xx` / `92xx` DID family as the Zoe Ph2). They
were then checked on the car, with logs taken at standstill, on the road and
during AC and DC charges. Method, evidence and the other DIDs read so far:
[renault-5-e-tech-obd](https://github.com/bchaintreuil/renault-5-e-tech-obd).

### Two ECUs in one poll cycle

Battery values are read from the battery management system (`DB`), general
vehicle values from the powertrain supervisor (`DA`). `data_commands` switches
between them on every cycle with `ATSH`, `ATCRA` and `ATFCSH`, the same way
`zoe2.json` does. With the same commands typed in the PID editor of the ABRP
app, values from both ECUs refresh together.

### Fields

| ABRP field | ECU | DID | Decoding | How it was checked |
|---|---|---|---|---|
| `soc` | `DB` | `229002` | raw / 100, % | user state of charge of the battery controller, not the percentage of the dashboard (see the notes) |
| `soe` | `DB` | `2291C8` | 24-bit unsigned, Wh | moves with the energy exchanged and with the state of charge |
| `soh` | `DB` | `229003` | raw / 100, % | from the sources only: it did not move in our logs |
| `voltage` | `DB` | `229006` | 32-bit unsigned, / 1024, V | equals the sum of the 92 cell voltages |
| `current` | `DB` | `229284` | 32-bit signed, mA, sign inverted | sign and scale agree with the energy counters of the battery, on the road and in charge |
| `kwh_charged` | `DB` | `229243` | 32-bit unsigned, / 1000, kWh | lifetime total; follows voltage x current over time during AC and DC charges |
| `batt_temp` | `DB` | `229012` | raw / 16 - 40, °C | equals the mean of the 12 probes (`229131` to `22913C`) |
| `batt_temp_min` | `DB` | `229013` | same | lowest of the 12 probes |
| `batt_temp_max` | `DB` | `229014` | same | highest of the 12 probes |
| `odometer` | `DA` | `22F4A6` | 32-bit unsigned, / 10, km | equals the copy kept by the battery (`DB` `22925F`); the dashboard shows its whole part |
| `vehicle_reported_speed` | `DA` | `2201F0` | raw / 100, km/h | equals the speed of the brake ECU |
| `ext_temp` | `DA` | `22F446` | 8-bit unsigned - 40, °C | within one degree of the dashboard |
| `is_charging` | `DA` | `223050` | 1 = charge active | checked against the battery current, AC and DC |
| `is_dcfc` | `DA` | `223088` | 1 = DC fast charge active | checked against the battery current; 0 in AC |
| `is_parked` | `DA` | `220296` | 1 = parking brake applied | checked on announced actions |

`DA` mirrors the standard SAE J1979 PIDs as DIDs `F4xx` (`F4A6` odometer,
`F40D` vehicle speed, `F446` ambient air temperature). `F40D` is the whole part
of `01F0`, which is why the profile reads `01F0`.

### Notes

- `soc` is the user state of charge of the battery controller. None of the DIDs
  read so far holds the percentage of the dashboard, which is on another scale:
  on this car `229002` reads a few points too high near empty, a few points too
  low near full, and about the same in between. ABRP may then show a few percent
  left when the dashboard is close to 0. When the dashboard first shows 100 %,
  `229002` is still about 3 points lower; it reached 100 before the end of the
  one slow AC charge logged. The value is sent without a correction,
  because the gap was measured on one car only and may change with the version,
  the age of the battery or the software. If another live data source sends the
  percentage of the dashboard, the value shown may move by a few percent from one
  source to the other.
- `soe` is sent in Wh, although the Telemetry API documentation gives kWh. With
  a kWh value the app shows 0 kWh remaining.
- The raw BMS current is positive into the pack, hence the leading `-` to match
  the ABRP convention (positive when the battery is discharging).
- `power` is not defined: the app computes it from `voltage` and `current`.
- `kwh_charged` is a lifetime total, as in the Hyundai / Kia lists. It counts
  the energy that enters the battery, so it is lower than the energy billed by
  a station. Energy recovered while driving goes to another counter
  (`229247`). Its increase was checked, not its absolute value: a gap with the
  total shown by the app of the manufacturer is not explained. In the only
  charge seen in ABRP with this field, still in progress, the energy added shown
  by the app did not seem to come from it.
- `is_charging` goes back to 0 when a slow AC charge ends, with the plug still
  in (one full charge logged). It was still at 1 in an earlier static scan made
  at the charge limit, with the ignition on and the car still drawing current
  from the mains.
- `is_parked` is an approximation: the car has no P position, so the profile
  reads the parking brake. It has once read 0 with the brake applied, while the
  car was asleep; it read 1 in the other logs taken with the car asleep.
- `min` / `max` bounds follow the pack: 230 V is 2.50 V per cell and 420 V is
  4.57 V per cell, wide on purpose; -400 A leaves room above a 100 kW DC charge
  and 600 A above full motor power at a low state of charge. The highest voltage
  seen so far is about 396 V (4.30 V per cell), at the end of one slow AC charge
  to 100 %; this is not a published limit.
- `batt_temp_min` and `batt_temp_max` are not listed in the Telemetry API
  documentation but are offered by the app's PID editor, which displays them
  as a temperature range.

### Not included

- `capacity`: left to ABRP, which has it in the vehicle model. `DA` `220324`
  gives the usable energy at 100 % of `229002`, in whole kWh; it changes with the
  temperature of the battery and has not been tried in the app.
- `soc_bms`: offered by the app's PID editor. What ABRP does with it is not
  known, so it is left out.
- `DB` `2291CF` is probably the mileage stored by the battery (name from CanZE).
  It is rewritten by steps, lags behind the odometer, and some distance may never
  be added to it, so it is not used.

### Scope

Checked on the 52 kWh / 110 kW version, model year 2026, one car and one
software level. No equation contains the battery capacity, but nothing has been
checked on a 40 kWh car. The `voltage`, `current` and `soe` bounds were derived
from the 52 kWh pack.

The decodings were checked in logs taken with other apps. In ABRP, the same
decodings were typed in the PID editor and used on one long drive and at the
start of an AC charge, with two differences: `soc_bms` (`229001`) was sent too,
and `soc` was adjusted there to follow the dashboard, while this file sends the
plain `229002`, as the first version of this profile did. `is_charging`,
`is_dcfc` and `is_parked` read as expected while charging. A DC charge, the end
of a charge, and the speed and `is_parked` on the road have not been checked in
the app. This file itself has not been loaded in ABRP.

The `renault:r5-e-tech:*` key in `obdble_cars.json` is a proposal: it needs to
be aligned with the model code ABRP uses for this car.
