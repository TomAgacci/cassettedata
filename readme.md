STATES-128
Copyright (C) 2026 Maximillian Smith

SPDX-License-Identifier: GPL-3.0-or-later

This program is free software: you can redistribute it
and/or modify it under the terms of the GNU General
Public License as published by the Free Software
Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will
be useful, but WITHOUT ANY WARRANTY; without even
the implied warranty of MERCHANTABILITY or FITNESS
FOR A PARTICULAR PURPOSE.

See the GNU General Public License for more details.

You should have received a copy of the GNU General
Public License along with this program.
If not, see https://www.gnu.org/licenses/.

# STATES-128 FIFO Capture Edition

Copyright (C) 2026 Max C Smith

STATES-128 is an experimental browser-based binary compression and cassette audio transport project using modular correlation, timing references and lossless reconstruction.

## Features

- Local file and folder input.
- PCF and PULSE compression with modular prediction and sparse exceptions.
- Disk-backed streaming PCF (PCFSTR02), 1 MiB blocks and a 16 MiB rolling shared block dictionary.
- Cross-file duplicate block detection within the dictionary window.
- Experimental mono WAV compiler and 128 recorded parity bits per frame.
- FIFO capture queue with separate audio and verified PULSE export.
- PULSE to PCF recovery and PCF to ZIP64 export.

## Getting started

Extract the distribution ZIP and open `index.html` (or `STATES-128-FIFO.html`) in desktop Edge or Chrome. No server or external JavaScript dependencies are required by the HTML. Disk-backed saving and audio capture require browser support and permission; a secure context may be necessary.

## Recording workflow

1. Select files or a folder.
2. Select **Compress to PCF** and save the intermediate file.
3. Select **Compress to PULSE** and save the compressed recording payload.
4. Review capacity diagnostics. If the selected mode fits, choose **Write audio**.
5. Save the WAV or use **PLAY TO TAPE RECORDER** with an appropriate line-level connection.

The separate **Save streaming PCF** button writes large archives incrementally to disk. Use **Restore streaming PCF** or the PCF-to-ZIP control to recover them. The streaming PCF format is not yet connected directly to the legacy PULSE/WAV writer.

## Recovery workflow

1. Select the recording rate used to write the tape.
2. Start capture, play the recording, and stop capture. Alternatively import a compatible WAV or PULSE.
3. Captured recordings enter the FIFO (First In, First Out) queue. Failed captures remain available for retry. Save original audio before closing the browser.
4. Save the verified PULSE from the queue.
5. Use **PULSE to PCF** to extract the intermediate archive.
6. Use **PCF to ZIP** to recover files to disk. A single original ZIP in a legacy PCF can be restored directly; streaming PCF is exported as a ZIP64 container.

## Technical parameters

| Parameter | Value |
|---|---|
| Audio budget | 1,680 seconds (28 minutes) |
| Nominal cassette side | 30 minutes |
| Maximum experimental bitrate | 64,000 bps |
| Audio sampling | 48 kHz mono |
| Frame size | 250 bytes |
| Payload per frame | 217 bytes |
| 64 kbps framed payload budget | 11,638,144 bytes |
| Virtual timing | 1 ps to 1 second in correlation descriptors |
| Streaming block size | 1 MiB |
| Shared block dictionary | Up to 16 MiB |

Virtual timing does not increase physical channel bandwidth. Compression depends on source redundancy; arbitrary data cannot be guaranteed to fit. The 64 MiB legacy intermediate limit still applies to the legacy writer/reader, but not the separate streaming PCF workflow. Physical cassette reliability at 64 kbps is unverified.

## Troubleshooting

- **CAPACITY FAIL:** Save PULSE and inspect the reported excess bytes and required reduction. Use a smaller source or multipart recording when needed.
- **PCF memory limit:** Use Save streaming PCF instead of the legacy compressor.
- **Capture decode failure:** Keep the original audio in the FIFO queue, select the correct recording mode and retry. Save the audio separately before closing the tab.
- **Disk access unavailable:** Open the page in a supported desktop browser and grant the requested file or directory permissions.

## Validation status

JavaScript syntax and the distribution ZIP integrity have been checked. Earlier component tests verified lossless dictionary reconstruction, streaming PCF reconstruction, PULSE-to-PCF decoding and ZIP64 generation on test data. End-to-end physical tape recovery, browser capture queue behavior and arbitrary large-file compression are not certified.

## License

SPDX-License-Identifier: GPL-3.0-or-later

STATES-128 is distributed under the GNU General Public License, version 3 or (at your option) any later version, without warranty. See the accompanying `LICENSE` file for the complete license text. Official license: https://www.gnu.org/licenses/gpl-3.0.html

