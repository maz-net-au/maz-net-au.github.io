# mIoT_core - Audio

Current at firmware version 3.6.1
Last updated 28th Nov 2026

## What is it?
The audio module plays sound through a speaker or other audio output wired to the device, such as the speaker on an ESP32 LyraT board. It is built from three parts:
* **Sinks** are the outputs, e.g. a speaker. They are hardware, so they only come from the config file.
* **Sources** are where the audio comes from: a file or a whole folder on the device or its SD card, a URL such as an internet radio station, or a phone connected over Bluetooth.
* **Routes** connect one source to one or more sinks. A route is what gets started and stopped.

Sources and routes can also be created and changed through the API while the device is running, and saved back to the config file.

Supported formats are MP3 and WAV (16-bit, mono or stereo). Music from a phone over Bluetooth plays whatever the phone plays.

### Which devices have it
Audio is only available on ESP32 boards with audio hardware, and not every board's firmware has every kind of source. A device has audio if `features.audio` is true in its status. On the current boards:

| Board | File (device) | File (SD card) | Url (http) | Url (https) | Bluetooth | Bluetooth control |
|---|---|---|---|---|---|---|
| ESP32 LyraT v4.3 | yes | yes | yes | no | yes | yes |

Bluetooth control (AVRCP) lets the device send play, pause, next and previous to the phone. Without it, a Bluetooth route can only be controlled from the phone.

The LyraT doesn't have room for internet streams alongside Bluetooth. A Url source on a device without them is kept in the config but won't play.

### How routes play
* A route plays until its source finishes, it's stopped, or something goes wrong. If it stops early, its `error` in the [status](#status) says why.
* A route whose source gives no audio for [endOfStreamMs](#endofstreamms) has finished, and is stopped with the error "source stalled".
* A sink plays one route at a time. Starting a route stops any other route that is playing to any of the same sinks: the newest one wins.
* A sink, and its speaker amplifier, is only powered up while a route is playing to it.
* Each route has its own volume, applied in software on top of the sink's volume.
* A route plays from a full input buffer, so short gaps from the network or the radio are absorbed instead of heard. If the buffer runs dry, it refills it before playing again, and counts a rebuffer.
* A paused route keeps its place: the source stays open and playing carries on from where it was. Its sinks stay powered, with a codec's output muted, so resuming is instant. A sink without a codec plays out the moment of audio already queued for it. Pausing an internet stream for long may make the server drop it: the route then plays what it had buffered and stops.
* Bluetooth routes are started and stopped by the phone: pressing play starts them, and pause stops them. On a device with Bluetooth control, the route's play, pause, next and previous actions are sent to the phone, and it starts and stops the route the same way.
* A route with [resume](#routesresume) on remembers its place, even across power loss. See [Resuming after power loss](#resuming-after-power-loss).
* A Url route waits for Wi-Fi before it connects, rather than failing, so one started at boot plays once the device is on the network.
* A route playing a folder goes from one track to the next without stopping. See [Playing a folder](#playing-a-folder).
* With [bluetoothOffForOtherSources](#bluetoothoffforothersources), Bluetooth is turned off while any other route is playing, and back on once none is. Phones are disconnected while it is off and reconnect afterwards.

### Playing a folder
A File source whose [location](#sourceslocation) is a folder plays every MP3 and WAV file in it, and in all the folders inside it.
* The tracks play in the order they are stored on the card, which is usually the order they were copied on, not alphabetical. Turn on [shuffle](#sourcesshuffle) for a pseudorandom order instead, which plays every track once and is different every pass.
* When the last track has played, the route stops, or starts again with [repeat](#sourcesrepeat) on.
* The [next and previous](#control-a-route) actions skip between tracks.
* A file that won't play is skipped. If none of them will, the route stops with an error.
* The folders are read when the route starts, which can take a few seconds for thousands of tracks. Files added to the card while it's playing aren't seen until the route is started again.
* The route's [status](#status) shows the track playing, and where it is in the order.

### Resuming after power loss
A route with [resume](#routesresume) on remembers where it is, for a device that loses power without warning, like one in a car.
* At boot, a route that was playing starts again from where it was, and one that was paused comes back paused.
* A folder keeps its play order, shuffled or not, and the track playing. If tracks have been added or removed, it still finds the same track. If that track has gone, it starts from the beginning.
* The position is saved every [saveStateMs](#savestatems) while playing, so up to that much replays after a power cut.
* Stopping keeps the place too: playing again carries on from there. The [restart](#control-a-route) action, or changing the route or its source while it's playing, starts from the beginning. So does playing to the end.
* A Url route that was playing connects again once Wi-Fi is up. A Bluetooth route that was playing asks the phone to play once it reconnects, on a device with Bluetooth control.
* The place is kept in [stateFilename](#statefilename) on the device's flash. It is about 150 to 300 bytes for each route with resume on. The file is only written when something has changed, so not at all while paused or stopped. That flash survives a power cut during a write.

## Contents
* [Config](#config) All the possible configuration parameters for sinks, sources and routes.
* [API](#api) HTTP requests that can be made to control audio, and to create sources and routes.
* [Events](#events) Using audio in event sets.
* [Status](#status) A description of the output `audio` property from any API request.

## Config
The file `/config/audio.json` is read and parsed at boot to configure the audio system.

### Version
The current audio config `_version` is **1**
This version will only increment when there are breaking config changes. Generally adding a field or deleting a field without adding a replacement would be considered "backwards compatible".

### Example
A LyraT v4.3 with its speaker, a file on the SD card, and a phone over Bluetooth:
```json
{
    "_version": 1,
    "inputBufferSize": 65536,
    "dmaBufferCount": 4,
    "dmaBufferLength": 512,
    "bluetoothBufferSize": 262144,
    "sinks": [
        {
            "name": "speaker",
            "type": 1,
            "codec": 1,
            "i2sPort": 0,
            "volume": 70,
            "pins": {
                "mclk": 0,
                "bclk": 5,
                "ws": 25,
                "dout": 26,
                "sda": 18,
                "scl": 23,
                "paEnable": 21
            }
        }
    ],
    "sources": [
        {
            "name": "sd",
            "type": 1,
            "location": "/sd/music/song.mp3"
        },
        {
            "name": "bt",
            "type": 3,
            "location": ""
        }
    ],
    "routes": [
        {
            "name": "sd",
            "source": "sd",
            "sinks": ["speaker"],
            "volume": 100,
            "autoStart": false
        },
        {
            "name": "bt",
            "source": "bt",
            "sinks": ["speaker"],
            "volume": 100,
            "autoStart": false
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
* Required: no (but recommended)

#### endOfStreamMs
A running route whose source gives no audio for this long has finished, and is stopped with the error "source stalled". This is what ends a route when an internet stream stops sending without closing the connection.
* Type: integer
* Range: 1+
* Units: milliseconds
* Default: 3000
* Required: no

#### saveStateMs
How often the place of a playing [resume](#routesresume) route is saved. Up to this much replays after a power cut. Shorter wears the flash faster: the default writes about 100 bytes every 10 seconds of playing. Pausing, stopping and changing track are saved straight away.
* Type: integer
* Range: 1000+
* Units: milliseconds
* Default: 10000
* Required: no

#### stateFilename
Advanced. The file on the device's flash that [resume](#routesresume) routes are remembered in. It is written by the device, not by hand.
* Type: string
* Default: "/state/audio.json"
* Required: no

#### connectTimeoutMs
How long to wait for a Url source's server to answer before giving up. Only used on devices that can play Url sources.
* Type: integer
* Range: 1000+
* Units: milliseconds
* Default: 5000
* Required: no

#### inputBufferSize
How much of the source each playing route reads ahead. A bigger buffer rides out longer gaps from the network or Bluetooth, but takes longer to fill before playback starts. 64KB is about 3 seconds of a 160kbps MP3. Boards with extra memory (PSRAM), like the LyraT, can afford 65536 or more.
* Type: integer
* Range: 2048+ (must hold at least one MP3 frame and the WAV header)
* Units: bytes
* Default: 32768
* Required: no

#### dmaBufferCount
Advanced. The number of output buffers each playing sink has, queued up for the speaker. More of them smooth over moments when the device is busy, but they come from the device's scarcest memory: on boards that use Bluetooth, raising them can stop sinks starting or drop the device off Wi-Fi. The queued audio keeps playing for a moment after a route stops.
* Type: integer
* Range: 2-128
* Default: 8
* Required: no

#### dmaBufferLength
Advanced. The length of each output buffer, in samples. The total queued audio is `dmaBufferCount * dmaBufferLength` samples: the defaults are 8192 samples, about 186ms at 44.1kHz. See [dmaBufferCount](#dmabuffercount).
* Type: integer
* Range: 8-1024
* Units: samples
* Default: 1024
* Required: no

#### taskStackSize
Advanced, leave it at the default. Working memory for playing File and Url sources. Too little crashes the device when it plays. Too much takes memory Wi-Fi and Bluetooth need.
* Type: integer
* Range: 4096+
* Units: bytes
* Default: 6144
* Required: no

#### pcmTaskStackSize
Advanced, leave it at the default. Like [taskStackSize](#taskstacksize), for Bluetooth, which needs less.
* Type: integer
* Range: 2048+
* Units: bytes
* Default: 3072
* Required: no

#### taskPriority
Advanced, leave it at the default. How audio is prioritised against the device's other work. The default puts it above the web server (10), so answering API requests doesn't interrupt the sound. Lower values make glitches more likely while the device is being polled.
* Type: integer
* Range: 1-24
* Default: 11
* Required: no

#### taskCore
Advanced, leave it at the default. Which of the ESP32's two processor cores plays the audio.
* Type: integer
* Values: 0, 1
* Default: 1
* Required: no

#### bluetoothBufferSize
How much Bluetooth audio can wait to be played. Wi-Fi and Bluetooth share the device's radio, so phones send audio in bursts, and a burst that doesn't fit is lost and heard as a glitch. If Bluetooth audio glitches, raise this: 262144 (about 1.5 seconds) has been glitch-free on a LyraT. Only used on devices with Bluetooth.
* Type: integer
* Range: 4096+
* Units: bytes (176400 is one second of 44.1kHz stereo)
* Default: 65536
* Required: no

#### bluetoothOffForOtherSources
When true, Bluetooth is turned off while any other route is starting or playing, and turned back on when none is. Bluetooth uses memory that the other sources and Wi-Fi need: on a LyraT, playing an MP3 from the SD card with Bluetooth on made the device drop off Wi-Fi. While it is off, the connected phone is disconnected, a playing Bluetooth route stops, and [Bluetooth](/bluetooth/readme.md) shows `ready: false`. Paired phones reconnect automatically when it comes back on, about a second after the other route stops. Only used on devices with Bluetooth.
* Type: boolean
* Default: true
* Required: no

#### resumePlayDelayMs
How long after a phone reconnects before a Bluetooth [resume](#routesresume) route asks it to play again. Asked sooner, a phone can accept the request without starting. Only used on devices with [Bluetooth control](#which-devices-have-it).
* Type: integer
* Range: 0+
* Units: milliseconds
* Default: 3000
* Required: no

#### sinks
An array of the audio outputs. Sinks can only be set in the config file. A sink with an invalid type, codec or pins is skipped, and the reason is written to the debug log.
* Type: array<object>
* Default: []
* Required: no (but nothing can play without one)

#### sinks[].name
The internal name used to refer to this sink in routes and APIs. Must be unique within this config file.
* Type: string
* Value: [a-zA-Z0-9_-]{1,20}
* Default: ""
* Required: yes

#### sinks[].type
The kind of output. See: [AudioSinkType](/enums/#audiosinktype)
* Type: enum
* Values:
  * 0: None (the sink is skipped)
  * 1: I2S, an I2S DAC or amplifier, or a codec chip when codec is set
* Default: 0 (None)
* Required: yes

#### sinks[].codec
A codec chip that needs setting up over I2C before it plays. See: [AudioCodec](/enums/#audiocodec)
* Type: enum
* Values:
  * 0: None, plain I2S with no control bus
  * 1: ES8388 (the LyraT's codec)
* Default: 0 (None)
* Required: no

#### sinks[].i2sPort
Which of the ESP32's two audio outputs (I2S ports) to use. Two sinks can't share one.
* Type: integer
* Values: 0, 1
* Default: 0
* Required: no

#### sinks[].codecAddress
The codec's I2C address. -1 uses the codec's default (0x10 = 16 for the ES8388).
* Type: integer
* Range: -1, 0-127
* Default: -1
* Required: no

#### sinks[].volume
The hardware volume of a codec. Plain I2S sinks have no hardware volume, so only the route volume applies to them. Can be changed with the `sinkvolume` [action](#control-a-sink).
* Type: integer
* Range: 0-100 (for the ES8388, 0 is -45dB and 100 is +4.5dB)
* Default: 70
* Required: no

#### sinks[].pins
The GPIO pins the audio hardware is wired to, named after the signals on its datasheet. -1 (or leaving it out) means "not connected". An I2S sink needs `bclk`, `ws` and `dout`. A codec also needs `mclk`, `sda` and `scl`. The [example](#example) has the LyraT v4.3's pins.
* Type: object
* Required: yes

#### sinks[].pins.mclk
The I2S master clock. Codecs need it, plain I2S DACs usually don't. On the ESP32 it can only be GPIO 0, 1 or 3.
* Type: integer
* Range: -1, 0-39
* Default: -1
* Required: for a codec

#### sinks[].pins.bclk
The I2S bit clock.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### sinks[].pins.ws
The I2S word select, also called LRCK or LRCLK.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### sinks[].pins.dout
The I2S data out from the ESP32 to the DAC or codec.
* Type: integer
* Range: 0-39
* Default: -1
* Required: yes

#### sinks[].pins.sda
The codec's I2C data line.
* Type: integer
* Range: -1, 0-39
* Default: -1
* Required: for a codec

#### sinks[].pins.scl
The codec's I2C clock line.
* Type: integer
* Range: -1, 0-39
* Default: -1
* Required: for a codec

#### sinks[].pins.paEnable
A pin that switches the speaker amplifier on. It is only on while a route is playing to the sink.
* Type: integer
* Range: -1, 0-39
* Default: -1
* Required: no

#### sinks[].pins.paActiveLow
True if the amplifier is on when [paEnable](#sinkspinspaenable) is low.
* Type: boolean
* Default: false
* Required: no

#### sources
An array of the places audio can come from. Sources can also be created and changed with the [API](#create-or-change-a-source).
* Type: array<object>
* Default: []
* Required: no

#### sources[].name
The internal name used to refer to this source in routes and APIs. Must be unique within this config file.
* Type: string
* Value: [a-zA-Z0-9_-]{1,20}
* Default: ""
* Required: yes

#### sources[].type
Where the audio comes from. See: [AudioSourceType](/enums/#audiosourcetype)
* Type: enum
* Values:
  * 0: None
  * 1: File, an MP3 or WAV file on the device's filesystem or SD card
  * 2: Url, an MP3 or WAV stream over http or https, e.g. a radio station. Only on [devices that have it](#which-devices-have-it): elsewhere the source is kept but won't play.
  * 3: Bluetooth, a paired phone playing music to the device. There can only be one Bluetooth source. Needs Bluetooth turned on (mode 2) in the [Bluetooth config](/bluetooth/readme.md#mode).
* Default: 0 (None)
* Required: yes

#### sources[].location
Where to find the audio. Ignored for Bluetooth sources.
* File: the path of a file, or of a folder to [play all of it](#playing-a-folder). Paths starting with the SD card's [mountPoint](/sdcard/readme.md#mountpoint) (e.g. `/sd/music/song.mp3`) are on the SD card. Anything else is on the device's own storage, uploaded like its config files (e.g. `/audio/chime.wav`). The [SD card list](/sdcard/readme.md#list-a-folder) API gives paths in this form.
* Url: an `http://` or `https://` address. Up to 5 redirects are followed, as radio stations' "listen" links often redirect to the real stream. https connections are encrypted but the server's certificate isn't checked.
* Type: string
* Default: ""
* Required: yes, except for Bluetooth

#### sources[].shuffle
For a folder: play the tracks in a pseudorandom order, which is different every time the route starts and every time it repeats. Each track plays once per pass.
* Type: boolean
* Default: false
* Required: no

#### sources[].repeat
For a folder: start again after the last track, instead of stopping the route.
* Type: boolean
* Default: false
* Required: no

#### routes
An array of connections from a source to one or more sinks. Routes can also be created and changed with the [API](#create-or-change-a-route).
* Type: array<object>
* Default: []
* Required: no

#### routes[].name
The internal name used to refer to this route in APIs and events. Must be unique within this config file.
* Type: string
* Value: [a-zA-Z0-9_-]{1,20}
* Default: ""
* Required: yes

#### routes[].source
The name of the source this route plays.
* Type: string
* Value: the name of one of the [sources](#sources)
* Default: ""
* Required: yes

#### routes[].sinks
The names of the sinks this route plays to.
* Type: array<string>
* Value: names of [sinks](#sinks)
* Default: []
* Required: yes

#### routes[].volume
The route's volume, applied in software on top of the sink's volume.
* Type: integer
* Range: 0-100
* Default: 100
* Required: no

#### routes[].autoStart
Start this route at boot.
* Type: boolean
* Default: false
* Required: no

#### routes[].resume
Remember where the route is, across stops and power loss, and carry on from there. See [Resuming after power loss](#resuming-after-power-loss). Leave it off for routes that should always play from the start, like a doorbell.
* Type: boolean
* Default: false
* Required: no

## API
Each of these returns the device's full state, like `/api/status`, which includes the `audio` object described in [Status](#status).

### Get Status
Retrieve the current state of the audio system.
* **GET** `/api/audio` (or `/api/status`)
* Response includes an `audio` object containing:
```json
{
    "audio": {
        "sinks": [
            {
                "name": "speaker",
                "codec": 1,
                "volume": 70,
                "active": true,
                "sampleRate": 44100
            }
        ],
        "sources": [
            {
                "name": "sd",
                "type": 1,
                "location": "/sd/music",
                "shuffle": true,
                "repeat": true
            },
            {
                "name": "bt",
                "type": 3,
                "location": "",
                "shuffle": false,
                "repeat": false,
                "connected": true,
                "peer": "3c:b0:ed:dd:26:1c",
                "peerName": "Pixel 7",
                "sampleRate": 44100
            }
        ],
        "routes": [
            {
                "name": "sd",
                "source": "sd",
                "sinks": ["speaker"],
                "volume": 100,
                "running": true,
                "error": "",
                "buffered": 61440,
                "rebuffers": 0,
                "track": "/sd/music/albums/song.mp3",
                "trackNumber": 12,
                "trackCount": 3104
            },
            {
                "name": "bt",
                "source": "bt",
                "sinks": ["speaker"],
                "volume": 100,
                "running": false,
                "error": ""
            }
        ]
    }
}
```

### Control a Route
Play, pause, stop or change the volume of a route.
* **GET** `/api/audio?name=<route_name>&action=<action>&value=<value>`
* Parameters:
  * name: The name of the route
  * action: One of:
    * "play": Start the route, or resume it if it's paused. It is opened and played by the audio task, so the response may still show it as not running.
    * "pause": Pause the route, keeping its place. A route still being opened starts paused.
    * "playpause": For a single button. Starts the route if it's stopped, otherwise pauses or resumes it.
    * "stop": Stop the route
    * "toggle": Start playing if it's not already, otherwise stop. a.k.a playstop
    * "restart": Start the route from the beginning, closing and reopening its source if it's already running. A [resume](#routesresume) route forgets its place.
    * "volume": Set the route's volume to value
    * "next": Skip to the next track of a folder
    * "previous": Go back to the previous track of a folder. From the first track it goes to the last with [repeat](#sourcesrepeat) on, and otherwise starts the first track again.
    * For a Bluetooth route on a device with [Bluetooth control](#which-devices-have-it), "play", "pause", "playpause", "stop", "next" and "previous" are sent to the phone.
  * value: (volume only) 0-100
* Examples:
  * `/api/audio?name=sd&action=play`
  * `/api/audio?name=sd&action=volume&value=50`
  * `/api/audio?name=car&action=playpause`

### Control a Sink
Change the hardware volume of a sink with a codec. It applies straight away if the sink is playing.
* **GET** `/api/audio?name=<sink_name>&action=sinkvolume&value=<value>`
* Parameters:
  * name: The name of the sink
  * value: 0-100
* Example: `/api/audio?name=speaker&action=sinkvolume&value=60`

### Create or Change a Source
Create a source, or replace the type and location of an existing one. Any running route using it restarts with the new source. Changes are lost at reboot unless they are [saved](#save).
* **GET** `/api/audio/source?name=<source_name>&type=<type>&location=<location>&shuffle=<bool>&repeat=<bool>`
* Parameters:
  * name: The name of the source
  * type: An [AudioSourceType](/enums/#audiosourcetype) value
  * location: The file path, folder path or url, URL-encoded. Required, but can be empty for Bluetooth.
  * shuffle: (optional) `true` or `false`, see [shuffle](#sourcesshuffle). Left out, it stays as it was (off for a new source).
  * repeat: (optional) `true` or `false`, see [repeat](#sourcesrepeat). Left out, it stays as it was (off for a new source).
* Returns 400 if a parameter is missing, the device can't play that type (e.g. Url on a [device without it](#which-devices-have-it)), or it would be a second Bluetooth source.
* Examples:
  * `/api/audio/source?name=sd&type=1&location=%2Fsd%2Fmusic%2Fsong.mp3`
  * `/api/audio/source?name=music&type=1&location=%2Fsd%2Fmusic&shuffle=true&repeat=true`

### Create or Change a Route
Create a route, or change an existing one's source, sinks or volume. A running route restarts with the change. Changes are lost at reboot unless they are [saved](#save).
* **GET** `/api/audio/route?name=<route_name>&source=<source_name>&sinks=<sink_list>&volume=<volume>&resume=<bool>`
* Parameters:
  * name: The name of the route
  * source: The name of an existing source
  * sinks: (optional for an existing route) Comma separated sink names. Leaving it out keeps the route's sinks.
  * volume: (optional) 0-100. Leaving it out keeps the route's volume (100 for a new route).
  * resume: (optional) `true` or `false`, see [resume](#routesresume). Left out, it stays as it was (off for a new route).
* Returns 400 if name or source is missing, the source or a sink doesn't exist, or it's a new route without sinks.
* Example: `/api/audio/route?name=kitchen&source=sd&sinks=speaker&volume=80`

### Save
Write the current sources and routes back to `/config/audio.json`, so changes made through the API survive a reboot. Everything else in the file (sinks and settings) is kept as it is. Nothing is written if the existing file can't be read.
* **GET** `/api/audio/save`
* Returns 500 if the file couldn't be read or written.

## Events
Audio routes and sinks can be controlled from event sets, with an action of `eventType` 13 (Audio). The `target`, `action` and `value` are the same as the `name`, `action` and `value` of the [route](#control-a-route) and [sink](#control-a-sink) APIs.
```json
{
    "eventType": 13,
    "target": "doorbell",
    "action": "restart",
    "value": 0
}
```
Audio can't be used as a condition source.

## Status
The audio status is returned as part of any API response that includes device state. The response includes:

* **sinks**: Array of sink objects containing:
  * **name**: The configured name of the sink
  * **codec**: The sink's [AudioCodec](/enums/#audiocodec)
  * **volume**: The sink's hardware volume, 0-100
  * **active**: Whether a route is playing to it, and so whether it is powered up
  * **sampleRate**: The sample rate the output is playing at, in Hz. 0 while it isn't active.
* **sources**: Array of source objects containing:
  * **name**: The name of the source
  * **type**: The source's [AudioSourceType](/enums/#audiosourcetype)
  * **location**: The file path, folder path or url
  * **shuffle**: Whether a folder plays in a shuffled order
  * **repeat**: Whether a folder starts again after its last track
  * Bluetooth sources also have:
    * **connected**: Whether a phone is connected
    * **peer**: The connected phone's Bluetooth address, or "" if none
    * **peerName**: The connected phone's name, if it has been learned since boot
    * **sampleRate**: The sample rate the phone set, in Hz. 0 until a phone has connected.
* **routes**: Array of route objects containing:
  * **name**: The name of the route
  * **source**: The name of its source
  * **sinks**: The names of its sinks
  * **volume**: The route's volume, 0-100
  * **resume**: Whether it remembers its place, see [resume](#routesresume)
  * **running**: Whether it is playing. A started route shows as not running while its source is being opened, or while a Url route waits for Wi-Fi.
  * **paused**: Whether it is paused. A paused route is still running.
  * **error**: Why the route last failed or stopped early, or "" if it didn't. Cleared when it next starts. The errors are:
    * "no source named '...'" and "no sink named '...'": the route refers to something that doesn't exist
    * "no sinks": the route has no sinks
    * "couldn't open '...'": the file doesn't exist, a folder has no MP3 or WAV files in it, the SD card isn't mounted, the server couldn't be reached, or Bluetooth isn't running
    * "none of its tracks would play, the last: ...": every track in a folder was skipped, and why the last one was
    * "sink '...' didn't start": usually not enough free memory for the output buffers. Lower [dmaBufferCount](#dmabuffercount) or [dmaBufferLength](#dmabufferlength).
    * "source stalled": no audio for [endOfStreamMs](#endofstreamms)
    * "not an MP3 or WAV stream": nothing playable was found in a full buffer
    * "only 16-bit mono or stereo PCM WAV is supported", "WAV header is missing or too big" and "WAV has no fmt chunk": an unsupported WAV file
    * "no memory for the MP3 decoder": the device didn't have the 16KB the MP3 decoder needs
  * Running routes also have:
    * **buffered**: Bytes of the source read ahead and waiting to play, up to [inputBufferSize](#inputbuffersize)
    * **rebuffers**: The number of times the buffer ran dry and playback paused to refill it. If this keeps rising, the source isn't keeping up.
    * Routes playing a folder also have:
      * **track**: The path of the track playing
      * **trackNumber**: Where it is in the play order, from 1
      * **trackCount**: The number of tracks in the folder and its subfolders
