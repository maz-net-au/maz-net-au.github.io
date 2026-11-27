# mIoT_core - Bluetooth

Current at firmware version 3.6.1
Last updated 16th Nov 2026

## What is it?
The Bluetooth module looks after the device's Bluetooth: its name, pairing, and the list of paired devices. It doesn't do anything useful by itself: other features use it. Currently that's [Audio](/audio/readme.md), which lets a paired phone play music through the device's speaker.

Bluetooth is only available on ESP32 devices whose firmware includes it (`features.bluetooth` is true in the device's status), and is off unless `/config/bluetooth.json` turns it on.

### Pairing
* The device has no screen or keyboard, so pairing uses "just works" pairing with no PIN to confirm.
* Paired devices can always find and connect to the device. New devices can only see it, and pair with it, while the pairing window is open. Open it with the [pair](#open-the-pairing-window) API.
* The window closes after one new device pairs, or when its time runs out.
* A device that pairs outside the window (it would need to already know the device's address) is unpaired straight away.
* Pairings are remembered by the device, so they survive a reboot and a firmware update. Each one takes a little of the device's settings storage, which is why [maxPaired](#maxpaired) limits them.
* At boot, and whenever Bluetooth turns back on, [Audio](/audio/readme.md) tries to reconnect to each paired device in turn, and the first one that's in range connects.

### Turned off while other audio plays
Bluetooth uses memory that Wi-Fi and the other features also need. To make room, [Audio](/audio/readme.md#bluetoothoffforothersources) turns it off while other audio sources play, and back on afterwards. While it's off, `ready` is false, phones are disconnected, and the [pair](#open-the-pairing-window) and [unpair](#unpair) actions are ignored.

## Contents
* [Config](#config) All the possible configuration parameters for Bluetooth.
* [API](#api) HTTP requests that can be made to pair and unpair devices.
* [Events](#events) Using Bluetooth in event sets.
* [Status](#status) A description of the output `bluetooth` property from any API request.

## Config
The file `/config/bluetooth.json` is read and parsed at boot to configure Bluetooth.

### Version
The current Bluetooth config `_version` is **1**
This version will only increment when there are breaking config changes. Generally adding a field or deleting a field without adding a replacement would be considered "backwards compatible".

### Example
```json
{
    "_version": 1,
    "name": "Kitchen Speaker",
    "mode": 2,
    "pairingWindowMs": 60000,
    "maxPaired": 4
}
```

### Fields

#### _version
This is used by the system to determine what properties to expect and for converting between firmware versions.
* Type: integer
* Range: 0+
* Default: 1
* Required: no (but recommended)

#### name
The name other devices see when they search for Bluetooth devices. Empty uses the device's name.
* Type: string
* Value: .{0,31}
* Default: "" (the device name)
* Required: no

#### mode
Which kinds of Bluetooth to run. Anything other than 1-3 leaves Bluetooth off. See: [BluetoothMode](/enums/#bluetoothmode)
* Type: enum
* Values:
  * 0: None, Bluetooth is off
  * 1: Ble, Bluetooth Low Energy only. Nothing in the firmware uses BLE yet.
  * 2: Classic, which audio needs. Use this one.
  * 3: Dual, Classic and BLE together. Uses more memory than either, which a device playing audio may not have.
* Default: 0 (None)
* Required: yes

Changing mode needs a reboot.

#### pairingWindowMs
How long the [pair](#open-the-pairing-window) action leaves the device discoverable when it isn't given a time.
* Type: integer
* Range: 1+
* Units: milliseconds
* Default: 60000
* Required: no

#### maxPaired
The most devices that can be paired at once. The [pair](#open-the-pairing-window) action is refused when this many are already paired: [unpair](#unpair) one first.
* Type: integer
* Range: 1+
* Default: 4
* Required: no

## API
Each of these returns the device's full state, like `/api/status`, which includes the `bluetooth` object described in [Status](#status). The actions only work while Bluetooth is on (`ready` is true) in Classic or Dual mode: otherwise they are ignored.

### Get Status
Retrieve the current state of Bluetooth.
* **GET** `/api/bluetooth` (or `/api/status`)
* Response includes a `bluetooth` object containing:
```json
{
    "bluetooth": {
        "ready": true,
        "mode": 2,
        "pairing": 42,
        "paired": [
            {
                "address": "3c:b0:ed:dd:26:1c",
                "name": "Pixel 7"
            }
        ]
    }
}
```

### Open the Pairing Window
Make the device discoverable, so a new phone can find it and pair. It is refused when [maxPaired](#maxpaired) devices are already paired.
* **GET** `/api/bluetooth?action=pair&value=<seconds>`
* Parameters:
  * value: (optional) How long to stay discoverable, in seconds. Leaving it out, or 0, uses [pairingWindowMs](#pairingwindowms).
* Example: `/api/bluetooth?action=pair&value=120`

### Unpair
Remove a paired device. It can take a moment to go, so it may still show in `paired` in this response.
* **GET** `/api/bluetooth?action=unpair&name=<address>`
* Parameters:
  * name: The device's address as shown in `paired`, e.g. `3c:b0:ed:dd:26:1c` (any case), or `all` to unpair every device
* Examples:
  * `/api/bluetooth?action=unpair&name=3c:b0:ed:dd:26:1c`
  * `/api/bluetooth?action=unpair&name=all`

## Events
Bluetooth can be controlled from event sets, with an action of `eventType` 14 (Bluetooth). The `action` and `value` are the same as the API's, and `target` is the API's `name`. For example, a button that opens the pairing window for two minutes:
```json
{
    "eventType": 14,
    "target": "",
    "action": "pair",
    "value": 120
}
```
Bluetooth can't be used as a condition source.

## Status
The Bluetooth status is returned as part of any API response that includes device state. The response includes:

* **ready**: Whether Bluetooth is on. False when it's turned off in the config, when it failed to start, or while [Audio](/audio/readme.md#bluetoothoffforothersources) has stopped it for another source.
* **mode**: The configured [BluetoothMode](/enums/#bluetoothmode)
* **pairing**: The seconds left in the pairing window, or 0 when it's closed
* **paired**: Array of paired device objects containing:
  * **address**: The device's Bluetooth address
  * **name**: The device's name. Only known once it has connected since boot, "" until then.

Whether a phone is connected and streaming is part of the [audio status](/audio/readme.md#status), on its Bluetooth source.
