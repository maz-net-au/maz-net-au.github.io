# mIoT_core - Camera

Current at firmware version 3.6.1
Last updated 16th Nov 2026

## What is it?
The camera module takes JPEG photos and live video streams from a camera module wired to an ESP32, such as an ESP32-CAM board. Photos and streams are fetched over HTTP, so they can be shown in a web page, saved by a home automation system, or recorded by a video recorder that accepts MJPEG streams.

The camera is only available on ESP32 devices whose firmware includes it (`features.camera` is true in the device's status). The OV2640, OV3660 and OV5640 cameras are supported.

### How it works
* The camera is off until a photo or stream is asked for, and turns itself off again after [idleTimeoutMs](#idletimeoutms) with no requests. It takes a moment to start, so the first photo after a quiet period is a little slower.
* Uploading files or firmware to the device while the camera is running can freeze it. Close any streams before uploading. Saving camera settings turns the camera off first for the same reason.
* Each open stream or photo download uses one of the camera's [frameBuffers](#framebuffers). When they are all in use, more requests fail until one finishes. With the default of 2, one stream and the occasional photo can run at once.
* Changing the frame size restarts the camera, which ends any open streams. The other [settings](#change-settings) apply straight away.
* Settings changed through the API are lost at reboot unless they are [saved](#save-settings).

## Contents
* [Config](#config) All the possible configuration parameters for the camera.
* [API](#api) HTTP requests for photos, streams and settings.
* [Status](#status) A description of the output `camera` property from any API request.

## Config
The file `/config/camera.json` is read and parsed at boot to configure the camera. If the required pins aren't set, the camera stays off until the config is fixed and the device rebooted.

### Version
The current camera config `_version` is **2**
Version 1 used the [pixelFormat](#pixelformat) numbers from before the ESP32 firmware moved to the newer camera driver, which put YUV420 in at 2 and moved every format from there up by one (JPEG went from 3 to 4). A version 1 `pixelFormat` of 2 or more is moved up by one when it's read, with a message in the log, and [saving the camera settings](#save-settings) writes the file as version 2.
This version will only increment when there are breaking config changes. Generally adding a field or deleting a field without adding a replacement would be considered "backwards compatible".

### Example
An AI-Thinker ESP32-CAM with its OV2640 camera:
```json
{
    "_version": 2,
    "pins": {
        "pwdn": 32,
        "reset": -1,
        "xclk": 0,
        "sda": 26,
        "scl": 27,
        "d0": 5,
        "d1": 18,
        "d2": 19,
        "d3": 21,
        "d4": 36,
        "d5": 39,
        "d6": 34,
        "d7": 35,
        "vsync": 25,
        "href": 23,
        "pclk": 22
    },
    "frameSize": 9,
    "jpegQuality": 12,
    "hMirror": false,
    "vFlip": false,
    "rotation": 0,
    "idleTimeoutMs": 30000,
    "sensor": {
        "brightness": 0,
        "contrast": 0,
        "saturation": 0,
        "wbMode": 0
    }
}
```

### Fields

#### _version
This is used by the system to determine what properties to expect and for converting between firmware versions.
* Type: integer
* Range: 0+
* Default: 1
* Required: no (but recommended)

#### pins
The GPIO pins the camera is wired to, named after the signals on the camera's connector. -1 (or leaving it out) means "not connected". `xclk`, `sda`, `scl`, `d0` to `d7`, `vsync`, `href` and `pclk` are required. The [example](#example) has the AI-Thinker ESP32-CAM's pins. Other boards list theirs in their documentation.
* Type: object
* Required: yes

#### pins.pwdn
The camera's power down pin. -1 if it isn't connected.
* Type: integer
* Range: -1, 0-39
* Default: -1
* Required: no

#### pins.reset
The camera's reset pin. -1 if it isn't connected.
* Type: integer
* Range: -1, 0-39
* Default: -1
* Required: no

#### pins.xclk
The clock the ESP32 gives the camera.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### pins.sda
The camera's control data line (also called SIOD).
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### pins.scl
The camera's control clock line (also called SIOC).
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### pins.d0 to pins.d7
The camera's eight picture data lines, `d0` to `d7`. Some boards number them D2 to D9 or Y2 to Y9: their first one is `d0` here.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes, all eight

#### pins.vsync
The camera's vertical sync line.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### pins.href
The camera's horizontal reference line.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### pins.pclk
The camera's pixel clock line.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### pins.led, pins.ledActiveHigh, pins.lamp
A status LED (and whether it lights when its pin is high), and a flash lamp. These are read but not used yet.
* Type: integer, boolean, integer
* Default: -1, true, -1
* Required: no

#### frameSize
The size of the photos and streams. Bigger frames take longer to send, so streams have fewer frames per second. Sizes above 13 (UXGA) need a 3MP or 5MP camera. Can be changed with the [settings](#change-settings) API.
* Type: enum
* Values:
  * 0: 96x96
  * 1: QQVGA 160x120
  * 2: QCIF 176x144
  * 3: HQVGA 240x176
  * 4: 240x240
  * 5: QVGA 320x240
  * 6: CIF 400x296
  * 7: HVGA 480x320
  * 8: VGA 640x480
  * 9: SVGA 800x600
  * 10: XGA 1024x768
  * 11: HD 1280x720
  * 12: SXGA 1280x1024
  * 13: UXGA 1600x1200 (the largest an OV2640 can do)
  * 14: FHD 1920x1080
  * 15: 720x1280 (portrait)
  * 16: 864x1536 (portrait)
  * 17: QXGA 2048x1536 (the largest an OV3660 can do)
  * 18: QHD 2560x1440
  * 19: WQXGA 2560x1600
  * 20: 1080x1920 (portrait)
  * 21: QSXGA 2560x1920 (OV5640)
* Default: 12 (SXGA 1280x1024)
* Required: no

#### jpegQuality
The JPEG compression. Lower numbers are better quality but bigger files, and so fewer frames per second in a stream. Can be changed with the [settings](#change-settings) API.
* Type: integer
* Range: 0-63
* Default: 10
* Required: no

#### hMirror
Mirror the picture left to right. Can be changed with the [settings](#change-settings) API.
* Type: boolean
* Default: false
* Required: no

#### vFlip
Flip the picture upside down (mirrored top to bottom). Can be changed with the [settings](#change-settings) API.
* Type: boolean
* Default: false
* Required: no

#### rotation
Rotate the picture, for a camera mounted upside down. Only 0 and 180 are possible. Can be changed with the [settings](#change-settings) API.
* Type: integer
* Values: 0, 180
* Default: 0
* Required: no

#### idleTimeoutMs
How long after the last photo or stream frame the camera turns itself off.
* Type: integer
* Range: 1+
* Units: milliseconds
* Default: 30000
* Required: no

#### frameBuffers
How many photos and streams can be in progress at once. Each takes memory for one full frame.
* Type: integer
* Range: 1+
* Default: 2
* Required: no

#### frameTtlMs
How long a photo or stream frame can be held before its buffer can be taken back for another request. This frees buffers left behind by clients that went away mid-download.
* Type: integer
* Range: 1+
* Units: milliseconds
* Default: 1000
* Required: no

#### grabMode
Advanced. Which frames the camera keeps.
* Type: enum
* Values:
  * 0: When empty. Uses less, but the first frames after a pause can be old.
  * 1: Latest. Always the newest frame.
* Default: 1 (Latest)
* Required: no

#### fbLocation
Advanced. Where the frames are kept. Leave it in PSRAM unless the board has none, in which case only small frames will work.
* Type: enum
* Values:
  * 0: PSRAM, the board's extra memory
  * 1: The ESP32's own memory
* Default: 0 (PSRAM)
* Required: no

#### pixelFormat
Advanced, leave it at the default. The camera's picture format. Photos and streams are only served as JPEG, so any other value means they won't return pictures.
* Type: enum
* Values:
  * 0: RGB565
  * 1: YUV422
  * 2: YUV420
  * 3: Greyscale
  * 4: JPEG
  * 5: RGB888
  * 6: Raw
  * 7: RGB444
  * 8: RGB555
* Default: 4 (JPEG)
* Required: no

#### xclkHz
Advanced. The clock speed given to the camera. Some cameras or boards give cleaner pictures at 10000000 or 20000000.
* Type: integer
* Units: Hz
* Default: 15000000
* Required: no

#### ledcTimer, ledcChannel
Advanced. The ESP32 timer and channel used to make the camera's clock. Only change these if another feature (such as PWM LEDs) uses timer 0 or channel 0.
* Type: integer
* Range: 0-3 (timer), 0-7 (channel)
* Default: 0, 0
* Required: no

#### initFailDelayMs
Advanced. How long to wait before resetting the camera's control lines when it fails to start.
* Type: integer
* Units: milliseconds
* Default: 100
* Required: no

#### sensor
Picture adjustments, applied every time the camera starts. Only the ones given are changed: the rest keep the camera's own defaults. Not every camera supports every adjustment.
* Type: object
* Required: no

| Key | Values | What it does |
|---|---|---|
| brightness | -2 to 2 | Brightness |
| contrast | -2 to 2 | Contrast |
| saturation | -2 to 2 | Colour saturation |
| sharpness | -2 to 2 | Sharpness |
| denoise | 0+ | Noise reduction |
| specialEffect | 0-6 | 0 none, 1 negative, 2 greyscale, 3 red tint, 4 green tint, 5 blue tint, 6 sepia |
| whiteBalance | 0, 1 | Automatic white balance off/on |
| awbGain | 0, 1 | Automatic white balance gain off/on |
| wbMode | 0-4 | White balance: 0 auto, 1 sunny, 2 cloudy, 3 office, 4 home |
| wbRed | 0-255 (OV2640), 0-4095 (OV3660, OV5640) | Red white balance gain, used when wbMode isn't 0 (auto) |
| wbGreen | 0-255 (OV2640), 0-4095 (OV3660, OV5640) | Green white balance gain, used when wbMode isn't 0 (auto) |
| wbBlue | 0-255 (OV2640), 0-4095 (OV3660, OV5640) | Blue white balance gain, used when wbMode isn't 0 (auto) |
| autoExposure | 0, 1 | Automatic exposure off/on |
| aec2 | 0, 1 | Improved automatic exposure for low light off/on |
| aeLevel | -2 to 2 | Automatic exposure adjustment |
| exposure | 0-1200 | Exposure, used when autoExposure is off |
| autoGain | 0, 1 | Automatic gain off/on |
| gain | 0-30 | Gain, used when autoGain is off |
| gainCeiling | 0-6 | Highest automatic gain: 0 is 2x, then doubling up to 6 for 128x |
| lensCorrection | 0, 1 | Lens shading correction off/on |
| blackPixelCorrection | 0, 1 | Black pixel correction off/on |
| whitePixelCorrection | 0, 1 | White pixel correction off/on |
| rawGamma | 0, 1 | Gamma correction off/on |
| downsize | 0, 1 | Downsizing off/on |
| colourBar | 0, 1 | Test pattern off/on |

##### White balance gains
Automatic white balance tries to make the whole picture average out to grey, so a scene that's mostly one colour, such as a view of trees, gets tinted the opposite colour (pink). To set it by hand, pick a [wbMode](#sensor) preset that's close, then adjust `wbRed`, `wbGreen` and `wbBlue` from the gains it sets. Turn a colour's gain down to take that colour out of the picture.
* Choosing a preset replaces all three gains with the preset's own values. The [status](#status) shows what they are, so look there after changing wbMode.
* The gains are applied after wbMode when the camera starts, so saved gains aren't overwritten by the preset they started from.
* While wbMode is 0 (auto) the gains are kept but have no effect. Automatic white balance doesn't show what gains it has chosen.
* On the OV2640 the gains are 0-255. The sunny preset is 94, 65, 84.
* On the OV3660 and OV5640 the gains are 0-4095. On the OV5640 the sunny preset is 1504, 1040, 1344.

## API

### Get Status
Retrieve the current state of the camera.
* **GET** `/api/status`
* Response includes a `camera` object containing:
```json
{
    "camera": {
        "running": true,
        "sensor": "OV2640",
        "idleMs": 120,
        "framesHeld": 1,
        "framesGrabbed": 5321,
        "size": 9,
        "quality": 12,
        "fliph": false,
        "flipv": false,
        "rotate": 0,
        "controls": {
            "wbMode": 1,
            "wbRed": 94,
            "wbGreen": 65,
            "wbBlue": 84
        }
    }
}
```

### Take a Photo
Take one JPEG photo.
* **GET** `/api/camera?action=capture`
* Returns the photo as `image/jpeg`.
* Returns 500 if the camera didn't start, or all the [frameBuffers](#framebuffers) are in use.
* Example: `<img src="http://<device>/api/camera?action=capture">`

### Stream Video
A live MJPEG video stream, which runs until the client disconnects. Browsers show it in an `<img>` tag, and most video recorders and home automation systems accept it as an "MJPEG camera".
* **GET** `/api/camera?action=stream`
* Returns a `multipart/x-mixed-replace` stream of JPEG frames.
* Returns 500 if the camera didn't start, or all the [frameBuffers](#framebuffers) are in use.
* Returns 400 if action is missing or isn't `capture` or `stream`.
* Example: `<img src="http://<device>/api/camera?action=stream">`

### Change Settings
Change the frame size, quality, mirroring or rotation. Only the settings given are changed. A new frame size restarts the camera, ending any open streams. Changes are lost at reboot unless they are [saved](#save-settings).
* **GET** `/api/camera/settings?size=<size>&quality=<quality>&fliph=<bool>&flipv=<bool>&rotate=<rotate>`
* Parameters (all optional):
  * size: A [frameSize](#framesize) value
  * quality: A [jpegQuality](#jpegquality) value, 0-63
  * fliph: `true` or `false`, see [hMirror](#hmirror)
  * flipv: `true` or `false`, see [vFlip](#vflip)
  * rotate: 0 or 180, see [rotation](#rotation)
  * Any [sensor](#sensor) key, such as `wbMode` or `wbRed`, with its number. These change straight away too.
* Returns the device's full state, including the `camera` object.
* Examples:
  * `/api/camera/settings?size=8&quality=12`
  * `/api/camera/settings?rotate=180`
  * `/api/camera/settings?wbMode=1&wbRed=80&wbGreen=70&wbBlue=90`

### Save Settings
Write the current frame size, quality, mirroring, rotation and [sensor](#sensor) adjustments to `/config/camera.json`, so they survive a reboot. The file is written as config [version](#version) 2. Everything else in the file is kept as it is. The camera turns off while it saves, and restarts with the next request.
* **GET** `/api/camera/save`
* Returns the device's full state, or 500 if the file couldn't be read or written.

## Status
The camera status is returned as part of any API response that includes device state. The response includes:

* **running**: Whether the camera is on. It's off until a photo or stream is asked for, and after [idleTimeoutMs](#idletimeoutms) without requests.
* **sensor**: The camera found when it last started: "OV2640", "OV3660", "OV5640" or "unknown". "" until it has started since boot.
* **idleMs**: Milliseconds since the last photo or stream frame was asked for (since boot if there hasn't been one)
* **framesHeld**: How many photos or stream frames are being sent right now, out of [frameBuffers](#framebuffers)
* **framesGrabbed**: The number of frames taken since boot
* **size**: The current [frameSize](#framesize)
* **quality**: The current [jpegQuality](#jpegquality)
* **fliph**: The current [hMirror](#hmirror)
* **flipv**: The current [vFlip](#vflip)
* **rotate**: The current [rotation](#rotation), 0 or 180
* **controls**: The current [sensor](#sensor) adjustments, by their config names, including the white balance gains the camera is using. Until the camera has started since boot, only the ones in the config file are shown.
