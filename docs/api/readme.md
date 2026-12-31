# HTTP API Reference

## Core APIs

### Device Status
```http
GET /api/status
```
Retrieve current device state including:
- Hardware information
- Network status
- Feature states
- Configuration details

```http
GET /api/status?boot=<boot>&status=<status>
```
Only send the state if it has changed: boot and status are the values from the last state received. Returns 304 Not Modified when nothing has changed

### System Control
```http
GET /api/reboot
```
Restart the device

```http
GET /api/resetall
```
Factory reset (clear all configuration)

```http
GET /api/logs
```
Retrieve debug logs (if enabled)

### Firmware Updates
```http
GET /api/updatecheck
```
Check for firmware updates from trusted hub

```http
GET /api/updateto?version=<version>
```
Update to specific firmware version

## Feature APIs

### RGB LED Control
```http
GET /api/rgb?pattern=<pattern>&colour=#RRGGBB
```
Control WS2812 LED strips
- pattern: LedPatterns enum value
- colour: Optional hex color

### PWM LED Control
```http
GET /api/pwmled?name=<name>&pattern=<pattern>&colour=#RRGGBB
```
Control PWM-based LEDs
- name: LED configuration name
- pattern: LedPatterns enum value
- colour: Optional hex color

Alternative channel control:
```http
GET /api/pwmled?name=<name>&r=<value>&g=<value>&b=<value>&w=<value>&c=<value>&o=<value>
```
Set individual channel values 0 to 2^BitDepth-1

### Analog Control
```http
GET /api/analog?name=<name>&value=<value>
```
Set an analog output pin
- name: Analog pin configuration name
- value: Raw output value (e.g. 0-1023 for 10 bit)

### Digital Control
```http
GET /api/digital?name=<name>&action=<action>
```
Control digital pins
- name: Pin configuration name
- action: on / off / toggle

### Timer Control
```http
GET /api/timer?name=<name>&action=<action>
```
Control timers
- name: Timer configuration name
- action: start / stop / startorreset

### Event Control
```http
GET /api/event?name=<name>
```
Trigger event sets
- name: EventSet configuration name

### Variable Control
```http
GET /api/variable?name=<name>&op=<op>&value=<value>
```
Modify variables
- name: Variable name
- op: MathOperator enum value
- value: Integer value

### AC Control
```http
GET /api/ac?power=<bool>&mode=<mode>&temperature=<temp>&fan=<speed>&verticalVane=<pos>&horizontalVane=<pos>
```
Update one or more settings at once (all optional, only the ones given are changed)
- power: true/false
- mode: 1 (HEAT) / 2 (DRY) / 3 (COOL) / 7 (FAN) / 8 (AUTO)
- temperature: 16-31°C
- fan: 0 (AUTO) / 1 (QUIET) / 2 (LOW) / 3 (MED) / 5 (HIGH) / 6 (MAX)
- verticalVane: 0 (AUTO) / 1-5 (Position) / 7 (SWING)
- horizontalVane: 0 (AUTO) / 1-5 (Position) / 8 (WIDE) / 12 (SWING)

```http
GET /api/ac?connect
```
Connect to the heat pump

### IR Control
See [IR](/ir/readme.md) for details.
```http
GET /api/ir?capture=<name>&khz=<carrier>&frames=<frames>
```
Start capturing IR code with given name. khz (default 38) and frames per press (default 3) are optional

```http
GET /api/ir?finish
```
Finish IR code capture

```http
GET /api/ir?cancel
```
Cancel IR code capture

```http
GET /api/ir?name=<name>
```
Send stored IR code

```http
GET /api/ir?delete=<name>
```
Delete stored IR code

### HID Control
See [HID](/hid/readme.md) for details.
```http
GET /api/hid?name=<name or key>&action=<action>&value=<taps>
```
Send a key over USB. name is a key from /config/hid.json or a key such as `ctrl%2Bt` or `volup`. action (optional): tap (default), down, up or release. value (optional): number of taps

### Power Meter
See [Power Meter](/powermeter/readme.md) for details.
```http
GET /api/powermeter?action=calibrate&voltage=<volts>&power=<watts>
```
Calibrate against a steady resistive load. power is optional: without it only the voltage is calibrated. The multipliers are saved to /config/powermeter.json. Returns 400 if a channel being calibrated has no reading

```http
GET /api/powermeter?action=resetEnergy
```
Set the energy count back to 0

### Camera Control
See [Camera](/camera/readme.md) for details.
```http
GET /api/camera?action=capture
```
Capture a single JPEG image

```http
GET /api/camera?action=stream
```
Start an MJPEG stream

```http
GET /api/camera/settings?size=<size>&quality=<quality>&fliph=<bool>&flipv=<bool>&rotate=<rotate>
```
Change camera settings (all optional, only the ones given are changed)
- size: frame size 0-21 (e.g. 8 = 640x480, 13 = 1600x1200)
- quality: JPEG quality 0-63, lower is better
- fliph / flipv: true/false
- rotate: 0 or 180
- Any other parameter is a sensor control named as in the `sensor` section of `/config/camera.json` (e.g. `brightness=1`), unknown names are ignored

```http
GET /api/camera/save
```
Save the current camera settings to `/config/camera.json`

### Audio Control
See [Audio](/audio/readme.md) for details.
```http
GET /api/audio?name=<route>&action=<action>&value=<value>
```
Control an audio route
- name: Route name
- action: start / stop / toggle / restart / volume / next / previous
- value: Volume 0-100 (volume action only)
- next / previous skip between tracks of a folder source

```http
GET /api/audio?name=<sink>&action=sinkvolume&value=<value>
```
Set a sink's hardware volume 0-100

```http
GET /api/audio/source?name=<name>&type=<type>&location=<location>&shuffle=<bool>&repeat=<bool>
```
Create or change a source
- type: AudioSourceType enum value
- location: File path, folder path or url (URL-encoded). Empty for Bluetooth. A folder plays every MP3 and WAV under it
- shuffle / repeat: true/false, for a folder (optional, left out keeps the current setting)

```http
GET /api/audio/route?name=<name>&source=<source>&sinks=<sink1,sink2>&volume=<volume>&resume=<bool>
```
Create or change a route
- source: Source name
- sinks: Comma separated sink names (optional for an existing route)
- volume: 0-100 (optional)
- resume: true/false, remember where it was across stops and power loss and carry on from there (optional, left out keeps the current setting)

```http
GET /api/audio/save
```
Save sources and routes to `/config/audio.json`

### Bluetooth Control
See [Bluetooth](/bluetooth/readme.md) for details.
```http
GET /api/bluetooth?action=pair&value=<seconds>
```
Open the pairing window so a new device can pair
- value: Seconds to stay discoverable (optional, 0 uses the configured default)

```http
GET /api/bluetooth?action=unpair&name=<address>
```
Unpair a device
- name: Device address (e.g. 3c:b0:ed:dd:26:1c) or `all`

### SD Card
See [SD Card](/sdcard/readme.md) for details.
```http
GET /api/sdcard/list?path=<path>&offset=<offset>&count=<count>
```
List one folder on the SD card, a page at a time
- path: Folder on the card (optional, default `/`)
- offset: Entries to skip (optional, default 0)
- count: Entries to return, 1-100 (optional, default 100)
- Returns `{"path", "offset", "entries", "more"}`. Folders end with `/`

## File System APIs

### List Files
```http
GET /fs/list
```
Return array of all files on filesystem

### Get File
```http
GET /fs/get?filename=<name>
```
Retrieve specific file content

### Delete File
```http
GET /fs/delete?filename=<name>
```
Remove file from filesystem

### Upload File
```http
POST /fs/set?filename=<name>
```
Write or overwrite file
- Body contains file content
- Returns 507 if there isn't enough space for the file

```http
POST /api/config?filename=<name>
```
Older form of `/fs/set`. Writes the file the same way but always returns 200

### Rename File
```http
GET /fs/rename?old=<name>&new=<name>
```
Rename or move a file

### Format File System
```http
GET /fs/format
```
Erase everything on the filesystem, including configuration and the website

### Static Files
```http
GET /
GET /setup
GET /web/<file>
GET /conf/<file>
GET /favicon.ico
```
- `/` and `/setup` serve `/web/index.html` and `/web/setup.html`
- `/web/` serves the device website from `/web/` on the filesystem
- `/conf/` serves any file from the root of the filesystem (e.g. `/conf/config/device.json`)

## Device Setup

### Configure Device
```http
POST /api/setup
```
Configure device settings. JSON body can include:
```json
{
    "name": "device name",
    "id": "device id",
    "hardwareModel": "model name",
    "ssid": "wifi name",
    "password": "wifi password",
    "isHidden": false,
    "deleteSsid": "wifi to remove",
    "apSSID": "ap mode name",
    "apPass": "ap mode password",
    "hubAddress": "http://hub.address"
}
```

## Response Format

Most APIs return a JSON object representing device state:

```json
{
    "device": {
        "id": "device_id",
        "name": "device_name",
        "version": "3.5.0"
    },
    "network": {
        "ip": "192.168.1.100",
        "mac": "AA:BB:CC:DD:EE:FF"
    },
    "features": {
        "analog": true,
        "digital": true,
        "rgb": false,
        "timers": true,
        "variables": true,
        "ir": false,
        "ac": false,
        "camera": false,
        "sdcard": true,
        "bluetooth": true,
        "audio": true,
        "hid": false,
        "powermeter": true
    },
    "analog": [...],
    "digital": [...],
    "rgb": {...},
    "timers": [...],
    "variables": [...],
    "ir": {...},
    "ac": {...},
    "camera": {...},
    "sdcard": {...},
    "bluetooth": {...},
    "audio": {...},
    "hid": {...},
    "powermeter": {...}
    }
}
```

## Common Enumerations

### EventTypes
```cpp
None = 0
DigitalPin = 1
Url = 2
RGB = 3
Timer = 4
AnalogPin = 5
EventSet = 6
Variable = 7
PWMLED = 8
Functions = 9
IR = 10
AC = 11
PowerMeter = 12
Audio = 13
Bluetooth = 14
HID = 15
```

### ACMode
```cpp
Heat = 1
Dry = 2
Cool = 3
Fan = 7
Auto = 8
```

### ACFanSpeed
```cpp
Auto = 0
Quiet = 1
Low = 2
Medium = 3
High = 5
Max = 6
```

### ACSwingV
```cpp
Auto = 0
Highest = 1
High = 2
Middle = 3
Low = 4
Lowest = 5
Swing = 7
```

### ACSwingH
```cpp
Auto = 0
LeftMax = 1
Left = 2
Middle = 3
Right = 4
RightMax = 5
Wide = 8
Swing = 12
```

### LedPatterns
```cpp
Off = 0
Solid = 1
RainbowCycle = 2
Pulse = 3
ColourCycle = 4
Toggle = 99
```

### AudioSourceType
```cpp
None = 0
File = 1
Url = 2
Bluetooth = 3
```

### MathOperator
```cpp
Nop = 0
Delete = 1
Equals = 2
Plus = 3
Minus = 4
Multiply = 5
Divide = 6
Modulus = 7
```

## Error Handling

- Failed requests return HTTP error codes
- Error details provided in response body
- Common errors:
  - 400: Invalid parameters
  - 404: Resource not found
  - 500: Internal error

## Best Practices

1. **Rate Limiting**
   - Avoid rapid repeated requests
   - Use appropriate intervals for polling
