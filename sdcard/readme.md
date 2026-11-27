# mIoT_core - SD Card

Current at firmware version 3.6.1
Last updated 16th Nov 2026

## What is it?
The SD card module mounts an SD card for large files, such as music for [Audio](/audio/readme.md). The device's config and website stay on its own storage, so the device works the same with or without a card.

The SD card is only available on ESP32 devices whose firmware includes it (`features.sdcard` is true in the device's status), and is off unless `/config/sdcard.json` exists.

### The card
* The card must be formatted as FAT32 (FAT16 and FAT12 also work). exFAT isn't supported, and the device never formats a card, so a card it can't read is left alone.
* Cards bigger than 32GB normally come formatted as exFAT and have to be reformatted as FAT32 on a computer. Windows' own format tool won't make FAT32 volumes over 32GB, so another tool is needed for those.
* Long file names (up to 255 characters) are supported.
* The card is only read at boot. A card put in later, or swapped, isn't seen until the device reboots.
* There are no APIs to upload or delete files on the card: copy files onto it with a computer.

### Wiring
The ESP32 can only use these pins for an SD card:

| Signal | GPIO |
|---|---|
| CLK | 14 |
| CMD | 15 |
| D0 | 2 |
| D1 | 4 (4-bit mode only) |
| D2 | 12 (4-bit mode only) |
| D3 | 13 (4-bit mode only) |

The LyraT's SD card slot is wired this way.

## Contents
* [Config](#config) All the possible configuration parameters for the SD card.
* [API](#api) HTTP requests that can be made to list the card's files.
* [Status](#status) A description of the output `sdcard` property from any API request.

## Config
The file `/config/sdcard.json` is read at boot. If it doesn't exist, the SD card module is off.

### Version
The current SD card config `_version` is **1**
This version will only increment when there are breaking config changes. Generally adding a field or deleting a field without adding a replacement would be considered "backwards compatible".

### Example
```json
{
    "_version": 1,
    "mountPoint": "/sd",
    "mode1bit": true
}
```

### Fields

#### _version
This is used by the system to determine what properties to expect and for converting between firmware versions.
* Type: integer
* Range: 0+
* Default: 1
* Required: no (but recommended)

#### mountPoint
Where the card's files appear. For example, with `/sd` a file `music/song.mp3` on the card is `/sd/music/song.mp3`, which is the path an audio [File source](/audio/readme.md#sourceslocation) uses.
* Type: string
* Value: / followed by a name, e.g. "/sd"
* Default: "/sd"
* Required: no

#### mode1bit
Use one data line instead of four. 1-bit mode is slower, but plenty for audio, and leaves GPIO 4, 12 and 13 free for other uses. Some boards won't boot with a card in 4-bit mode, because GPIO 12 also sets the board's flash voltage at startup.
* Type: boolean
* Default: true
* Required: no

## API

### Get Status
Retrieve the current state of the SD card.
* **GET** `/api/status`
* Response includes an `sdcard` object containing:
```json
{
    "sdcard": {
        "mounted": true,
        "cardType": 3,
        "totalBytes": 8152956928,
        "usedBytes": 12718080
    }
}
```

### List a Folder
List the files and folders in one folder on the card, a page at a time. Folders with thousands of files can be listed by asking for one page after another.
* **GET** `/api/sdcard/list?path=<path>&offset=<offset>&count=<count>`
* Parameters:
  * path: (optional) The folder, relative to the card, e.g. `/music`. Default `/`, the card's root.
  * offset: (optional) The number of entries to skip. Default 0.
  * count: (optional) The most entries to return, 1-100. Default 100.
* Returns 404 with the reason as text if the card isn't mounted or the folder doesn't exist.
* Response:
```json
{
    "path": "/sd/music",
    "offset": 0,
    "entries": [
        "/sd/music/song.mp3",
        "/sd/music/albums/"
    ],
    "more": true
}
```
  * **path**: The folder that was listed, including the mount point
  * **offset**: The offset that was asked for
  * **entries**: The files and folders, as full paths including the mount point, in the order they are stored on the card (not sorted). Folders end with `/`. A file's path can be used as an audio [File source](/audio/readme.md#sourceslocation) location as it is.
  * **more**: Whether there are more entries after these. Ask for the next page with `offset` increased by `count`.
* Examples:
  * `/api/sdcard/list?path=/music`
  * `/api/sdcard/list?path=/music&offset=100&count=100`

## Status
The SD card status is returned as part of any API response that includes device state. The response includes:

* **mounted**: Whether a card is mounted. False when there's no card, it isn't FAT formatted, or the module is off.
* Mounted cards also have:
  * **cardType**: The kind of card:
    * 0: None
    * 1: MMC
    * 2: SD, standard capacity (up to 2GB)
    * 3: SDHC/SDXC, high capacity
    * 4: Unknown
  * **totalBytes**: The size of the card's filesystem, in bytes
  * **usedBytes**: The space used by files, in bytes
