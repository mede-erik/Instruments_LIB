# WeAct Logic Analyzer V2: USB protocol

The device has no programming manual. This page is what the application driver (`weact_la`) implements; it was written from the open source host driver `libsigrok/src/hardware/wch-ch32h417-libusb/` of the U3LogicAnalyzer software (<https://github.com/WeActStudio/WeActStudio.U3LogicAnalyzer>, branch `WeActStudio`, GPL-3.0-or-later; the application is GPL-3.0 too). The firmware is not public in that folder, so the points marked **unverified** are known only from the host code and must be checked on the instrument (see `TESTING.md`, section "Logic analyzers").

## Device

| Item | Value |
|---|---|
| USB ID | `1A86:5537` (in IAP update mode `1A86:FE17`, not used) |
| Model | the USB serial number string starts with `b5`: WeAct Logic Analyzer V2 (16 logic channels). Starting with `01`: the CH32H417 board with 2 extra ADC channels (not in the library) |
| Interface | 0, alternate setting 0, bulk transfers only (no vendor control requests) |
| Channels | D0 to D15. The device has two widths only: **8 bit** (channels 1 to 8, one byte per sample) and **16 bit** (channels 9 to 16 enabled, two bytes per sample) |
| Input level | 1.0 to 3.3 V; threshold 0.60 to 1.50 V in 0.05 V steps |
| Trigger | none in the device: the host runs a software trigger on the stream |

## Endpoints

| Endpoint | Direction | Use |
|---|---|---|
| `0x01` | OUT | commands, 64-byte packets |
| `0x81` | IN | replies, 32-byte packets |
| `0x82` | IN | logic samples (continuous stream after START) |
| `0x83` | IN | ADC samples (not used) |

Bulk reads must use a buffer of at least the endpoint `wMaxPacketSize` (1024 bytes on USB 3). The host driver keeps 32 asynchronous transfers of 256 kB in flight on `0x82`; with fewer the device FIFO overflows at high sample rates.

## Framing

Command (host to device): `[cmd, len, payload...]`, zero padded to 64 bytes, `len` at most 62.
Reply (device to host): `[cmd | 0x10, len, status, payload...]`. `len` counts the status byte plus the payload; `status` 0x00 is success; `len` 0 means no status and no payload (success). A missing reply within 500 ms is an error.

## Commands

| Command | Payload | Reply | Meaning |
|---|---|---|---|
| `0xA0` | `[width, rate_index, key_stop]` | `0xB0` | set the logic parameters; `width` is `0x08` or `0x10`; firmware 0.1 reads two bytes only |
| `0xA1` | `[hi, lo]` | `0xB1` | input level, 16 bit big endian: `0x8000 \| code`, `code = round(10 * (1.0 + (threshold - 0.6) * 2.3 / 0.9))`, 10 to 33 |
| `0xA2` | none | none | start the stream |
| `0xA3` | none | none | stop the stream (also the abort) |
| `0xA4` | none | `0xB4: [width, rate_index, key_count]` | read the parameters (two bytes on firmware 0.1) |
| `0xA5` | none | `0xB5: 1 byte` | read the input level (meaning of the byte **unverified**) |
| `0xAC` | none | `0xBC: [firmware, hardware]` | versions; firmware >= 2 has the key and the LED |
| `0xAF` | `[percent]` | `0xBF` | LED brightness 0 to 100 (firmware >= 2) |

`0xAE` (enter IAP update mode) is never sent by the library.

Start sequence: read and drop stale replies on `0x81`; `0xA3`; `0xA0`; `0xA2`; read `0x82`. Stop: `0xA3`. There is no end-of-capture marker: the host counts the samples, stops the stream with `0xA3` and ends the record. If no data arrives for 500 ms the link is considered lost.

## Sample rates (the index sent in `0xA0`)

| USB | Width | Rates (MHz) |
|---|---|---|
| 3 | any | 200, 187.5, 175, 162.5, 156.25, 150, 137.5, 125, 112.5, 100, 93.75, 87.5, 81.25, 78.125, 75, 68.75, 50, 40, 30, 20, 16, 12, 8, 6, 4 (indexes 0 to 24) |
| 2 | 16 bit | 20, 16, 12, 8, 6, 4 |
| 2 | 8 bit | 40, 30, 20, 16, 12, 8, 6, 4 |

The USB speed is read from `bcdUSB` of the device descriptor (3.0 or higher is USB 3). The mapping between the index and the clock, and the bit order of the 16-bit samples (low byte first, bit 0 = D0) are **unverified**.

## Data rate

16 channels at 200 MHz are 400 MB/s, close to what a USB 3.0 bulk pipe can carry; whether the firmware sustains it is **unverified**. See the throughput tests in `TESTING.md`.
