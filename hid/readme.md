# mIoT_core - HID

Current at firmware version 3.6.2
Last updated 24th Dec 2026

## What is it?
The HID module makes the device a USB keyboard. Plugged into a computer or media player, it sends keypresses and media keys (volume, play/pause, ...) when told to by an event set or the API. Combined with [IR](/ir/readme.md), it turns any IR remote into a keyboard, e.g. to control Kodi with its [keyboard shortcuts](https://kodi.wiki/view/Keyboard_controls).

HID needs a board with native USB: the ESP32-S2 or ESP32-S3, in firmware built with the HID feature (`features.hid` is true in the device's status). The `s2_mini_ir` build for the LOLIN S2 Mini has both IR and HID.

The device shows up on the host as a USB keyboard named after the device (its `deviceName`), made by "mIoT", so several of them can be told apart. It doesn't need a driver.

### USB serial
The USB port is the keyboard, so it isn't a serial port as well. To upload firmware over USB, put the board in download mode: hold its 0 (boot) button, press and release RST, then let go of 0. After uploading, press RST to start the new firmware. The debug output (`mIoT_SERIALDEBUG`) goes to UART0 instead (GPIO43 TX, GPIO44 RX on the ESP32-S2).

## Contents
* [Config](#config) All the possible configuration parameters for HID.
* [Keys](#keys) How to write a key.
* [API](#api) HTTP requests to send keys.
* [Events](#events) Sending keys from event sets.
* [Status](#status) A description of the output `hid` property from any API request.

## Config
The file `/config/hid.json` is read and parsed at boot to configure HID. It names the keys, so that event sets and the web page can refer to them. It's optional: event sets can send any [key](#keys) without it.

### Version
The current HID config `_version` is **1**
This version will only increment when there are breaking config changes. Generally adding a field or deleting a field without adding a replacement would be considered "backwards compatible".

### Example
Some of Kodi's shortcuts:
```json
{
    "_version": 1,
    "keys": [
        { "name": "kodiUp", "label": "Up", "key": "up" },
        { "name": "kodiDown", "label": "Down", "key": "down" },
        { "name": "kodiLeft", "label": "Left", "key": "left" },
        { "name": "kodiRight", "label": "Right", "key": "right" },
        { "name": "kodiSelect", "label": "OK", "key": "enter" },
        { "name": "kodiBack", "label": "Back", "key": "backspace" },
        { "name": "kodiHome", "label": "Home", "key": "esc" },
        { "name": "kodiContextMenu", "label": "Menu", "key": "c" },
        { "name": "kodiInfo", "label": "Info", "key": "i" },
        { "name": "kodiPlayPause", "label": "Play/Pause", "key": "space", "webDisplay": true },
        { "name": "kodiStop", "label": "Stop", "key": "x", "webDisplay": true },
        { "name": "kodiForward", "label": "Fast forward", "key": "f" },
        { "name": "kodiRewind", "label": "Rewind", "key": "r" },
        { "name": "kodiSubtitles", "label": "Subtitles", "key": "t" },
        { "name": "kodiVolUp", "label": "Vol +", "key": "+" },
        { "name": "kodiVolDown", "label": "Vol -", "key": "-" },
        { "name": "kodiMute", "label": "Mute", "key": "f8" },
        { "name": "kodiPowerMenu", "label": "Power menu", "key": "s" }
    ]
}
```

### Fields

#### _version
This is used by the system to determine what properties to expect and for converting between firmware versions.
* Type: integer
* Range: 0+
* Default: 1
* Required: no (but recommended)

#### keys
The named keys.
* Type: array of objects
* Required: no

### Key fields

#### name
The name event sets and the API use to send the key. Must be unique.
* Type: string
* Required: yes

#### label
The text shown on the key's button on the web page.
* Type: string
* Default: the name
* Required: no

#### key
The key to send, with any modifier keys held down with it. See [Keys](#keys). A key that can't be read is skipped, with a message in the log.
* Type: string
* Required: yes

#### webDisplay
Whether the web page shows a button to send the key.
* Type: boolean
* Default: false
* Required: no

## Keys
A key is written as any modifiers, each followed by `+`, then the key: `ctrl+shift+q`. Names are not case sensitive, single characters are.

Modifiers: `ctrl`, `shift`, `alt` and `gui` (the Windows or Command key). They are the left hand ones.

The key is one of:
* **A single character**, typed as on a US keyboard: `a`, `5`, `=`, `-`, `\`, `.`, `,`, ` ` (space). Capital letters and the shifted symbols hold shift: `T` is shift+t and `+` is shift+=.
* **A key name:** `up`, `down`, `left`, `right`, `enter`, `esc`, `backspace`, `tab`, `space`, `insert`, `delete`, `home`, `end`, `pageup`, `pagedown`, and `f1` to `f24`.
* **A media key:** `volup`, `voldown`, `mute`, `playpause`, `stop`, `next`, `prev`, `ff` (fast forward), `rewind`. These control the host's volume and media player rather than typing.
* **A HID usage id**, for any other keyboard key: `0x` and its id in hex, e.g. `0x65` for the menu key. See the Keyboard/Keypad page of the USB HID Usage Tables.

## API
Each of these returns the device's full state, like `/api/status`, which includes the `hid` object described in [Status](#status).

### Get Status
* **GET** `/api/hid` (or `/api/status`)

### Send a Key
* **GET** `/api/hid?name=<name>&action=<action>&value=<taps>`
* Parameters:
  * name: The name of a key in the config, or a [key](#keys) (URL-encoded: `+` is `%2B`, `\` is `%5C`)
  * action: (optional) What to do with the key:
    * `tap`: (default) press and release it
    * `down`: press it and leave it held
    * `up`: release it
    * `release`: release every key, whatever name is
  * value: (optional) For `tap`, how many times to press it, 1 - 20. Default 1
* Examples:
  * `/api/hid?name=kodiPlayPause`
  * `/api/hid?name=ctrl%2Bt`
  * `/api/hid?name=down&value=5`

## Events
Keys are sent from event sets with an action of `eventType` 15 (HID). The `target` is the API's `name`, and `action` and `value` are the same as the API's. For example, an event set that presses Kodi's down arrow:
```json
{
    "name": "kodiDown",
    "actions": [
        { "eventType": 15, "target": "kodiDown" }
    ]
}
```
or, without a config entry, `"target": "down"`. To trigger it from an IR remote button, set the IR command's [onReceive](/ir/readme.md#onreceive) to the event set's name. See [IR events](/ir/readme.md#receiving).

HID can't be used as a condition source.

## Status
The HID status is returned as part of any API response that includes device state. The response includes:

* **connected**: Whether a host has the device connected as a keyboard. Keys sent while it isn't are dropped.
* **keys**: Array of key objects containing:
  * **name**: The key's [name](#name)
  * **label**: Its [label](#label)
  * **display**: Its [webDisplay](#webdisplay)
