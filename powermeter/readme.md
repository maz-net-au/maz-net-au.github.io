# mIoT_core - Power Meter

Current at firmware version 3.6.2
Last updated 1st Jan 2027

## What is it?
The power meter module reads the energy metering chip found in many smart plugs and sockets. It reports mains voltage, current, active power, apparent power, power factor and the energy used, on the device's web page and through the API.

It supports the pulse output chips that work the same way:
* **BL0937**
* **HLW8012**
* **CSE7759**, which is HLW8012 compatible

Each chip has three pins connected to the ESP:
* **CF** sends pulses at a frequency proportional to the active power (watts).
* **CF1** sends pulses at a frequency proportional to either the current or the voltage, chosen by SEL.
* **SEL** is driven by the ESP to choose whether CF1 measures the current or the voltage.

The firmware counts the pulses with interrupts. CF is measured continuously. CF1 alternates between voltage and current, one [interval](#interval) each. See [How readings are taken](#how-readings-are-taken) for the timing.

The chips only differ in their constants, so the readings are worked out as "pulse frequency × multiplier". The multipliers depend on the plug's own sense resistor and voltage divider, so a new plug should be [calibrated](#calibration) against a known load.

The power meter is in every firmware build (`features.powermeter` is true). It does nothing unless `/config/powermeter.json` sets its pins.

## Contents
* [How readings are taken](#how-readings-are-taken) How often each value is read, over what period, and its limits.
* [Config](#config) All the possible configuration parameters for the power meter.
* [Calibration](#calibration) How to make the readings accurate.
* [API](#api) HTTP requests to calibrate and reset the energy count.
* [Events](#events) Resetting the energy count from event sets, and using readings in conditions.
* [Status](#status) A description of the output `powermeter` property from any API request.

## How readings are taken
The timings below use the default [interval](#interval) of 2 seconds. They all scale with it.

### Power and energy (CF)
* Every CF pulse is counted by an interrupt, all the time. None are missed between readings, and none are thrown away.
* Power is worked out once per interval, and the status shows it until the next one. It is averaged over the whole pulses since the last pulse of the previous reading. At normal loads that period is the last interval. At low power, with less than one pulse per interval, the period stretches back to the previous pulse, up to 30 seconds.
* If no pulse arrives in an interval, the power can be at most one pulse per time since the last pulse. The reading is lowered to that, so when a load switches off it drops to under a watt at the next reading. After 30 seconds with no pulses it reads 0.
* Energy adds up every pulse counted, at each reading. One pulse is [powerMultiplier](#powermultiplier) watt-seconds, about 1.4 W·s (0.0004 Wh) on a PC191HA. The status shows it in kWh to 3 decimal places (1 Wh). It's kept in memory only: a reboot or [reset](#reset-energy) starts it again from 0.
* The smallest power it reads is about one pulse every 30 seconds, roughly 0.05 W on a PC191HA.

### Voltage and current (CF1)
CF1 can only measure one of them at a time, so they take turns:
1. SEL is set to voltage. The first 200 ms are ignored while the chip settles.
2. The pulses in the remaining 1.8 seconds give the voltage, from the time between the first and last pulse.
3. SEL is set to current, and the same 200 ms settle and 1.8 second count give the current.
4. Back to step 1.

So:
* Voltage and current are each measured for 1.8 seconds out of every 4.
* Each one updates every 4 seconds. In between, the status shows the last value.
* A new value is shown at the next power reading after its window ends, up to 2 seconds later. So when you read it, its window can have ended up to about 6 seconds earlier.
* It needs at least 2 pulses in the 1.8 seconds, about 1 Hz to be reliable, or it reads 0. That's about 13 mA (3 W at 240 V) on a PC191HA. Voltage is always far above this, at about 1770 Hz.

### Derived values
* **Apparent power** is voltage × current, and **power factor** is power / apparent power.
* Voltage, current and power come from different time windows. On a steady load that doesn't matter. On a load that changes from second to second, such as a fridge starting or a computer, these two can be off for a reading or two.
* Power factor is 0 when either power or current reads 0. It's capped at 1.

### Choosing an interval
* **Shorter:** power, voltage and current update more often and react faster, but each window has fewer pulses. Currents under a few tens of mA read 0 more often.
* **Longer:** better for small loads and steadier numbers, but slower to show changes.
* The minimum is 500 ms. That leaves 300 ms per voltage or current window, after the 200 ms settle.

### When the status changes
Readings are worked out continuously, and every API request returns the latest values. The device's status count, which tells the web page and hub there's something new to fetch, only goes up when a reading moves noticeably:
* voltage by 1 V
* current by 10 mA or 2%
* power by 1 W or 2%
* energy by 0.01 kWh

So the web page doesn't refresh for small jitter.

## Config
The file `/config/powermeter.json` is read at boot to configure the power meter. Calibrating through the [API](#api) writes the whole file again, with the new multipliers.

### Version
The current power meter config `_version` is **1**
This version will only increment when there are breaking config changes. Generally adding a field or deleting a field without adding a replacement would be considered "backwards compatible".

### Example
A PC191HA smart plug (ESP8285, BL0937), after calibration:
```json
{
    "_version": 1,
    "chip": "bl0937",
    "selPin": 12,
    "selInverted": false,
    "cfPin": 4,
    "cf1Pin": 5,
    "interval": 2000,
    "voltageMultiplier": 0.135034,
    "currentMultiplier": 0.0115955,
    "powerMultiplier": 1.407253
}
```
The same model plugs can share a calibrated config, which gets them within a few percent. See [Calibration](#calibration) to make each one more accurate.

### Fields

#### _version
This is used by the system to determine what properties to expect and for converting between firmware versions.
* Type: integer
* Range: 0+
* Default: 1
* Required: no (but recommended)

#### chip
Which metering chip the plug has. Before calibration, it sets the starting multipliers from the chip's datasheet.
* Type: string
* Values:
  * `bl0937`
  * `hlw8012`
  * `cse7759`
* Default: `bl0937`
* Required: no

#### selPin
The GPIO connected to the chip's SEL pin.
* Type: integer
* Range: 1+ (GPIO0 can't be used)
* Default: 0 (power meter disabled)
* Required: yes

#### selInverted
Whether the board inverts SEL. When it's false, the pin is set high to measure voltage and low to measure current, as at the chip. Some boards invert this.

To check, read the [status](#status) with nothing plugged in. `raw.voltageHz` should be steady and well above 0 (around 1700 Hz on a BL0937 plug at 240 V), and `raw.currentHz` should be 0. If they're the other way round, change this setting.

Tasmota templates mark some SEL pins as inverted ("SELi") where this setting still needs to be false. The PC191HA is one of these.
* Type: boolean
* Default: false
* Required: no

#### cfPin
The GPIO connected to the chip's CF (power) pin. It needs interrupt support, so on an ESP8266 it can't be GPIO16.
* Type: integer
* Range: 1+
* Default: 0 (power meter disabled)
* Required: yes

#### cf1Pin
The GPIO connected to the chip's CF1 (current or voltage) pin. It needs interrupt support, so on an ESP8266 it can't be GPIO16.
* Type: integer
* Range: 1+
* Default: 0 (power meter disabled)
* Required: yes

#### interval
How often power is worked out, and how long each voltage or current window lasts (the window includes the 200 ms settle). Voltage and current each update every 2 intervals. See [How readings are taken](#how-readings-are-taken).
* Type: integer
* Range: 500+
* Units: milliseconds
* Default: 2000
* Required: no

#### voltageMultiplier
Volts per Hz of CF1 while it's measuring voltage. Set by [calibration](#calibration).
* Type: float
* Default: from the chip's datasheet, [currentResistor](#currentresistor) and [voltageDivider](#voltagedivider)
* Required: no

#### currentMultiplier
Amps per Hz of CF1 while it's measuring current. Set by [calibration](#calibration).
* Type: float
* Default: from the chip's datasheet, [currentResistor](#currentresistor) and [voltageDivider](#voltagedivider)
* Required: no

#### powerMultiplier
Watts per Hz of CF. Each CF pulse is this many watt-seconds of energy. Set by [calibration](#calibration).
* Type: float
* Default: from the chip's datasheet, [currentResistor](#currentresistor) and [voltageDivider](#voltagedivider)
* Required: no

#### currentResistor
The resistance of the plug's current sense (shunt) resistor. It's only used to work out the default multipliers when they aren't set.
* Type: float
* Units: ohms
* Default: 0.001
* Required: no

#### voltageDivider
The ratio of the plug's voltage divider, (R upper + R lower) / R lower. It's only used to work out the default multipliers when they aren't set.
* Type: float
* Default: 1517 for the BL0937, 2351 for the HLW8012 and CSE7759
* Required: no

## Calibration
The multipliers from the datasheet are only a starting point. They can easily be 10% out, because the plug's resistor values are guesses. Calibrating sets all three multipliers from a load whose power you know.

### With a known load
1. Use a large, steady, purely resistive load. A kettle is ideal. A heater, toaster or incandescent bulb also works. Don't use anything with a motor or power supply.
2. Work out its actual power:
   * **Best:** unplug it and let it cool. Measure its resistance with a multimeter across the plug's active and neutral pins, with its switch on. Its power is V² / R.
   * **Easier:** use its rating plate. A range such as "220-240 V 1850-2200 W" means 2200 W at 240 V, and it scales with V². Plates are only accurate to about ±5-10%.
3. Get the mains voltage, for example from a solar inverter or smart meter. Voltage drops a little under load. The meter shows how much, as `raw.voltageHz` falls when the load is switched on.
4. With the load running steadily for at least two [intervals](#interval) (about 5 seconds), call:
   `/api/powermeter?action=calibrate&voltage=<volts>&power=<watts>`

On a resistive load the power factor should then read about 1.00.

### Voltage only
With nothing plugged in, `/api/powermeter?action=calibrate&voltage=<volts>` sets only the voltage multiplier. The current and power multipliers stay as they are.

### From another calibrated meter
To calibrate a plug without working out the load's power again:
1. Plug it into a calibrated plug.
2. Plug the load into it, so both measure the same load at the same time.
3. Read the calibrated plug's `voltage` and `power`, and pass them to the new plug's calibrate API.

This gets each plug as accurate as the reference one.

## API
Each of these returns the device's full state, like `/api/status`, which includes the `powermeter` object described in [Status](#status).

### Get Status
* **GET** `/api/powermeter` (or `/api/status`)

### Calibrate
* **GET** `/api/powermeter?action=calibrate&voltage=<volts>&power=<watts>`
* Parameters:
  * voltage: The actual mains voltage right now
  * power: (optional) The actual power of the load right now. Without it, only the voltage is calibrated.
* The new multipliers are saved to `/config/powermeter.json`.
* It returns HTTP 400 if any channel being calibrated has no reading, for example when no load is on or the pins aren't set up.
* Examples:
  * `/api/powermeter?action=calibrate&voltage=239.3`
  * `/api/powermeter?action=calibrate&voltage=234.3&power=1960`

### Reset Energy
Sets the energy count back to 0.
* **GET** `/api/powermeter?action=resetEnergy`

## Events
Event sets can reset the energy count with an action of `eventType` 12 (PowerMeter) and an `action` of `resetEnergy`. For example, from a [timer](/timer/readme.md) at midnight to count each day's use:
```json
{
    "name": "resetDailyEnergy",
    "actions": [
        { "eventType": 12, "action": "resetEnergy" }
    ]
}
```

### Conditions and variables
The readings can be used as a condition source, or to set a [variable](/variables/readme.md), with `sourceType` 12 (PowerMeter). The `sourceName` picks the reading. Values are whole numbers:

| sourceName | Value |
|------------|-------|
| `power` (or empty) | Active power in watts |
| `voltage` | Voltage in volts |
| `current` | Current in milliamps |

Conditions are checked against the latest reading. Power updates every [interval](#interval) (2 seconds by default), and voltage and current every 2 intervals, so a value can come from a window that ended up to about 6 seconds earlier. See [How readings are taken](#how-readings-are-taken). For example, an event set that only runs its actions while the plug is drawing more than 1000 W:
```json
{
    "name": "checkKettle",
    "condition": { "sourceType": 12, "sourceName": "power", "operator": 1, "value": 1000 },
    "actions": [
        { "eventType": 1, "target": "status", "action": "on" }
    ]
}
```

## Status
The power meter status is returned as part of any API response that includes device state. For example:
```json
{
    "powermeter": {
        "enabled": true,
        "chip": "bl0937",
        "voltage": 234.3,
        "current": 8.366,
        "power": 1960.2,
        "apparentPower": 1960.1,
        "powerFactor": 1,
        "energy": 0.054,
        "raw": {
            "cfHz": 1392.871,
            "voltageHz": 1735.12,
            "currentHz": 721.5
        }
    }
}
```

* **enabled**: Whether the pins are configured and the meter is running
* **chip**: The [chip](#chip) from the config
* **voltage**: Mains voltage (V)
* **current**: Current (A). It reads 0 below about 1 pulse per interval.
* **power**: Active power (W), the "real" power that's billed
* **apparentPower**: Voltage × current (VA)
* **powerFactor**: Power / apparent power, from 0 to 1. It's 0 when nothing is drawing power.
* **energy**: Energy used since the device booted or the count was [reset](#reset-energy) (kWh). It isn't saved, so a reboot sets it back to 0.
* **raw**: The pulse frequencies the readings are worked out from, for checking pins and [selInverted](#selinverted) and for calibrating:
  * **cfHz**: CF frequency (power)
  * **voltageHz**: CF1 frequency while measuring voltage
  * **currentHz**: CF1 frequency while measuring current

See [How readings are taken](#how-readings-are-taken) for how often each value updates, and [When the status changes](#when-the-status-changes) for when the web page and hub fetch new values.
