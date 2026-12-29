# mIoT_core - IR

Current at firmware version 3.6.2
Last updated 24th Dec 2026

## What is it?
The IR module receives and sends infrared remote control codes. A received button can trigger an [event set](/enums/#eventtypes), for example to send a keypress with [HID](/hid/readme.md), turn on a relay, or send a different IR code to another device. A stored code can be sent from an event set, the API or the web page, so the device can stand in for a TV or amplifier remote.

IR is available in firmware built with the IR feature (`features.ir` is true in the device's status), on ESP8266 and ESP32 boards. It needs an IR receiver module (e.g. a TSOP38238 or VS1838B) to receive and/or an IR LED (usually through a transistor) to send.

### Raw codes
Codes aren't decoded into a protocol. Each one is stored as the raw mark and space timings the receiver saw, in microseconds, and sent by switching the LED at the carrier frequency for each mark. This works the same for every remote (NEC, Sony, RC5, RC6, air conditioners, ...) without any protocol-specific code.

The receiver strips the carrier frequency, so it can't be measured: choose it when capturing (38kHz suits most remotes, Sony uses 40kHz). Everything else is measured while capturing.

### Capturing
1. Start a capture with a name ([API](#start-a-capture)). The carrier and the number of frames sent per press are chosen here.
2. Press the button on the remote a few times. Each different code seen is kept, up to 8. Remotes with a toggle bit (RC5, RC6) send one of two codes on alternate presses, so press it at least twice. A short "button held" frame (e.g. NEC's) is kept as the repeat frame. The gap between the frames of one press is measured, so sending can match it.
3. Finish the capture. The new command is added to `/config/ir.json`, which is rewritten.

Capturing a name that already exists replaces its codes and keeps its other settings (label, events, ...).

### Presses, long presses and held buttons
A remote repeats its code for as long as a button is held. The device turns that stream of frames into presses:

* A press starts with the first frame of a command. It's over when no frame has arrived for [debounceTime](#debouncetime).
* Frames of the same command and the same code within that time are the same press, so a held button triggers once.
* A frame of the same command but a different code (the other toggle state of an RC5/RC6 remote) is a new press straight away, so quick repeated presses all register, however fast. Remotes that send the same code every press need a gap of [debounceTime](#debouncetime) between presses.

What triggers depends on whether the command has an [onLongPress](#onlongpress) event:

* **Without onLongPress:** [onReceive](#onreceive) triggers as soon as the press starts. If the button is still held after [longPressTime](#longpresstime), onReceive triggers again every [holdRepeatRate](#holdrepeatrate) until it's let go, like a key held on a keyboard. Set [holdRepeat](#holdrepeat) false on a command (e.g. a power toggle) to never repeat it.
* **With onLongPress:** nothing triggers when the press starts. Holding the button for [longPressTime](#longpresstime) triggers onLongPress once. Letting go before then triggers onReceive. That's when the press ends, [debounceTime](#debouncetime) after the last frame, or as soon as another button is pressed, so a short press on these buttons is slower than on the others.

A button only counts as held while its frames keep arriving about as often as they did between its last two frames, so repeats stop within about one frame of letting go, and a quick tap never becomes a long press.

While the device is sending, its receiver is muted so it doesn't capture its own code. Frames from a remote during that time are lost.

## Contents
* [Config](#config) All the possible configuration parameters for IR.
* [API](#api) HTTP requests to capture, send and delete codes.
* [Events](#events) Sending IR codes from event sets, and triggering event sets from received codes.
* [Status](#status) A description of the output `ir` property from any API request.

## Config
The file `/config/ir.json` is read and parsed at boot to configure IR. The device rewrites it whenever a capture finishes or a command is deleted, keeping every field described here.

### Version
The current IR config `_version` is **2**
Version 1 stored codes decoded into protocols. Those commands are skipped with a message in the log, and have to be captured again.

### Example
```json
{
    "_version": 2,
    "txPin": 33,
    "rxPin": 7,
    "txInverted": false,
    "carrierKhz": 38,
    "dutyCycle": 33,
    "timeout": 15,
    "tolerance": 25,
    "matchSlack": 100,
    "repeatDelay": 40,
    "bufferSize": 300,
    "debounceTime": 250,
    "longPressTime": 600,
    "holdRepeatRate": 120,
    "captureWebDisplay": false,
    "commands": [
        {
            "name": "sonyPower",
            "label": "TV Power",
            "webDisplay": true,
            "sendRepeats": 1,
            "repeatType": 1,
            "carrierKhz": 40,
            "frames": 3,
            "frameGap": 25781,
            "holdRepeat": false,
            "irCodes": [
                { "raw": "2445,564,1245,565,622,581,1243,566,621,581,1244,566,620,581,621,581,1243,567,620,581,621,580,621,581,620" }
            ]
        },
        {
            "name": "rc6Ok",
            "label": "OK",
            "webDisplay": false,
            "frames": 3,
            "onReceive": "kodiSelect",
            "onLongPress": "kodiContextMenu",
            "irCodes": [
                { "raw": "2694,866,460,431,..." },
                { "raw": "2694,866,460,431,..." }
            ]
        }
    ]
}
```

### Fields

#### _version
This is used by the system to determine what properties to expect and for converting between firmware versions.
* Type: integer
* Range: 0+
* Default: 1
* Required: yes (2)

#### txPin
The GPIO the IR LED (or its transistor) is connected to. -1 for none (receive only).
* Type: integer
* Range: -1, or a GPIO that can be an output
* Default: -1
* Required: no

#### rxPin
The GPIO the IR receiver's output is connected to. -1 for none (send only). It needs to support interrupts.
* Type: integer
* Range: -1, or a GPIO that can be an input
* Default: -1
* Required: no

If both pins are -1 the commands aren't loaded.

#### txInverted
Set when the LED is on while the pin is low, e.g. driven by a PNP transistor or wired from 3.3V to the pin.
* Type: boolean
* Default: false
* Required: no

#### carrierKhz
The carrier frequency used to send commands that don't have their own [carrierKhz](#command-carrierkhz).
* Type: integer
* Range: 1 - 255
* Units: kHz
* Default: 38
* Required: no

#### dutyCycle
The part of each carrier cycle the LED is on.
* Type: integer
* Range: 1 - 100
* Units: percent
* Default: 33
* Required: no

#### timeout
The silence that ends a received frame. It needs to be longer than the longest space within a frame, and shorter than the gap between frames.
* Type: integer
* Range: 1 - 255
* Units: milliseconds
* Default: 15
* Required: no

#### tolerance
How far a received timing can be from the stored one and still match, as a percentage of the stored timing.
* Type: integer
* Range: 0 - 100
* Units: percent
* Default: 25
* Required: no

#### matchSlack
A fixed amount added to the [tolerance](#tolerance), because receivers stretch marks and shorten spaces by a similar amount whatever their length.
* Type: integer
* Range: 0 - 65535
* Units: microseconds
* Default: 100
* Required: no

#### repeatDelay
The gap between the repeats of a command sent with [sendRepeats](#sendrepeats) more than 1.
* Type: integer
* Range: 0+
* Units: milliseconds
* Default: 100
* Required: no

#### bufferSize
The most timings a received frame can have. Longer frames (some air conditioner remotes) are discarded with a message in the log. Uses 2 bytes of memory per timing.
* Type: integer
* Range: 8 - 65535
* Default: 300
* Required: no

#### debounceTime
How long after a button's last frame its press is over. It needs to be longer than the time between the frames the remote repeats while a button is held (about 110ms for NEC and RC6, 45ms for Sony), with some margin for a missed frame. Shorter makes short presses on [long press](#onlongpress) buttons quicker, and lets remotes without a toggle bit press the same button again sooner.
* Type: integer
* Range: 0+
* Units: milliseconds
* Default: 500
* Required: no

#### longPressTime
How long a button has to be held for its [onLongPress](#onlongpress) event, or, on commands without one, before it starts [repeating](#holdrepeatrate).
* Type: integer
* Range: 0 - 65535
* Units: milliseconds
* Default: 600
* Required: no

#### holdRepeatRate
How often [onReceive](#onreceive) repeats while a button without an [onLongPress](#onlongpress) event is held. 0 turns repeating off for every command.
* Type: integer
* Range: 0 - 65535
* Units: milliseconds
* Default: 120
* Required: no

#### captureWebDisplay
The [webDisplay](#webdisplay) given to newly captured commands.
* Type: boolean
* Default: false
* Required: no

#### commands
The stored commands. Usually created by [capturing](#capturing), then edited to add labels and events.
* Type: array of objects
* Required: no

### Command fields

#### name
The name used to send the command, and shown in the status. Must be unique.
* Type: string
* Required: yes

#### label
The text shown on the command's button on the web page.
* Type: string
* Default: the name
* Required: no

#### webDisplay
Whether the web page shows a button to send the command.
* Type: boolean
* Default: false
* Required: no

#### onReceive
The event set triggered when the command is received. See [Presses, long presses and held buttons](#presses-long-presses-and-held-buttons).
* Type: string (an event set name)
* Default: "" (nothing)
* Required: no

#### onLongPress
The event set triggered when the button is held for [longPressTime](#longpresstime). When set, [onReceive](#onreceive) waits for the button to be let go and doesn't repeat.
* Type: string (an event set name)
* Default: "" (no long press)
* Required: no

#### holdRepeat
Whether [onReceive](#onreceive) repeats while the button is held. Only used when there's no [onLongPress](#onlongpress).
* Type: boolean
* Default: true
* Required: no

#### preSend
The event set triggered just before the command is sent, e.g. to turn on a relay powering the LED.
* Type: string (an event set name)
* Default: ""
* Required: no

#### postSend
The event set triggered after the command has been sent.
* Type: string (an event set name)
* Default: ""
* Required: no

#### frames
How many times the code is sent for one press, with [frameGap](#framegap) between them. Most remotes send the code at least 2 or 3 times for a short press, and some devices (Sony) ignore fewer. Chosen when capturing.
* Type: integer
* Range: 1 - 5
* Default: 3
* Required: no

#### frameGap
The silence between [frames](#frames), measured while capturing.
* Type: integer
* Units: microseconds
* Default: 25000 when not measured
* Required: no

#### <a id="command-carrierkhz"></a>carrierKhz
The carrier frequency to send this command at. Chosen when capturing. 0 uses the global [carrierKhz](#carrierkhz).
* Type: integer
* Range: 0 - 255
* Units: kHz
* Default: 0
* Required: no

#### sendRepeats
How many times a press is sent each time the command is sent, [repeatDelay](#repeatdelay) apart. Each one is [frames](#frames) frames long.
* Type: integer
* Range: 1 - 255
* Default: 1
* Required: no

#### repeatType
What's sent for the repeats 2 and later. See [IRRepeatTypes](/enums/#irrepeattypes)
* Type: enum
* Values:
  * 0: None, send once whatever sendRepeats is
  * 1: Same, send the full code every time
  * 2: Max, send the short repeat frame ([repeatRaw](#repeatraw)) for repeats 2 and later
* Default: 1 (Same), or 2 when a repeat frame was captured
* Required: no

#### irCodes
The codes received for the command. Each is an object with `raw`: the timings in microseconds, starting with a mark, separated by commas. Sending cycles through them, one per press, so the toggle state alternates the way the remote does it. Receiving any of them triggers the command.
* Type: array of objects
* Required: yes

#### repeatRaw
The short "button held" frame captured from the remote (e.g. NEC's), in the same format as `raw`. Receiving it keeps a press going.
* Type: string
* Default: none
* Required: no

## API
Each of these returns the device's full state, like `/api/status`, which includes the `ir` object described in [Status](#status).

### Get Status
* **GET** `/api/ir` (or `/api/status`)

### Start a Capture
* **GET** `/api/ir?capture=<name>&khz=<carrier>&frames=<frames>`
* Parameters:
  * capture: The command's name
  * khz: (optional) The carrier frequency to send it at. Default 38
  * frames: (optional) The frames to send per press, 1 - 5. Default 3
* Example: `/api/ir?capture=sonyPower&khz=40&frames=3`

### Finish a Capture
Saves the command, if any codes were received.
* **GET** `/api/ir?finish`

### Cancel a Capture
* **GET** `/api/ir?cancel`

### Send a Command
Sending is queued (up to 16), and one press is sent per loop.
* **GET** `/api/ir?name=<name>`

### Delete a Command
* **GET** `/api/ir?delete=<name>`

## Events

### Sending
IR commands are sent from event sets with an action of `eventType` 10 (IR), with the command's name as the `target`. `action` and `value` aren't used.
```json
{
    "eventType": 10,
    "target": "sonyVolUp"
}
```
IR can't be used as a condition source.

### Receiving
Received commands trigger the event sets named in [onReceive](#onreceive) and [onLongPress](#onlongpress). For example, an RC6 remote's up button sending the up arrow key with [HID](/hid/readme.md), and its volume button turning up the TV with a Sony code. `/config/ir.json` (codes shortened):
```json
"commands": [
    { "name": "rc6Up", "onReceive": "kodiUp", "irCodes": [ ... ] },
    { "name": "rc6VolUp", "onReceive": "tvVolUp", "irCodes": [ ... ] },
    { "name": "sonyVolUp", "carrierKhz": 40, "frames": 3, "irCodes": [ ... ] }
]
```
`/config/events.json`:
```json
"events": [
    { "name": "kodiUp", "actions": [ { "eventType": 15, "target": "up" } ] },
    { "name": "tvVolUp", "actions": [ { "eventType": 10, "target": "sonyVolUp" } ] }
]
```
Holding the up button repeats the up arrow, like holding the key. Holding volume up repeats the Sony code, though more slowly than [holdRepeatRate](#holdrepeatrate): the receiver is muted while each one is sent, so the remote's frames are missed and the press is seen again only when they're heard.

## Status
The IR status is returned as part of any API response that includes device state. The response includes:

* **captureWebDisplay**: The [captureWebDisplay](#capturewebdisplay) setting
* **isCapturing**: Whether a capture is in progress
* **captureName**: The name being captured
* **captured**: How many different codes the capture has received so far
* **capturedRepeat**: Whether the capture has received a short repeat frame
* **lastLength**: The number of timings in the last frame received. Useful to check a remote is being heard at all, and for comparing with the stored codes when one won't match.
* **frames**: The number of frames received since boot, matched or not. Watching it while holding a button shows whether the remote is being heard: a held button adds one about every 100ms. Gaps mean frames are being lost, which ends the press and makes the next frame a new one.
* **lastMatch**: The name of the last command received, or ""
* **commands**: Array of command objects containing:
  * **name**: The command's [name](#name)
  * **label**: Its [label](#label)
  * **display**: Its [webDisplay](#webdisplay)
