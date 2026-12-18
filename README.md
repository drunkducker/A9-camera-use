# A9 camera conversion to local Wi-Fi video

**Bench record · December 18, 2026 · OpenBeken camera firmware 1.5.6**

We replaced the Linklemo factory application on one A9 camera. The Windows writer programmed **289 of 289 sectors** and the camera's flash CRC matched the image. After reboot, a phone displayed the camera image at [192.168.4.1/cam](http://192.168.4.1/cam) and the page identified itself as **fw 1.5.6**.

The goal was to view the camera on a phone or PC over local Wi-Fi without signing into Linklemo. An ESP32-C5 development board served as a USB-to-serial adapter during installation. The camera runs the new firmware on its own BK7252N processor.

**Already flashed?** Go straight to [Phone setup and local video](#phone-setup-and-local-video). You do not need to flash again to change Wi-Fi settings.

[Hardware](#hardware-identification) · [Wiring](#probe-holder-and-wiring) · [Serial troubleshooting](#getting-two-way-communication) · [Build](#building-the-firmware-on-github) · [Installation](#the-windows-installation) · [Results](#what-the-logs-showed) · [Recovery](#updates-and-recovery)

> **Scope and risk.** A9 is a product label shared by different boards. Match the processor, sensor, flash and bootloader before using this build. We proceeded without a factory backup on this unit. That decision means we have no verified way to restore its original application. For another camera, make and keep a private, full backup of that specific unit before writing.

## Phone setup and local video

The following steps come from the [camera port's setup guide](https://github.com/pingwiner/bk7252n-camera/blob/4bdac263920d1c1966a483927c47226870fad9d3/docs/HOWTO.md). They describe how to reproduce the setup. We confirmed direct viewing. Connecting through a home router remains a separate step.

1. **Connect directly.** With the camera powered, look for a network named `OpenBK7252N_XXXXXXXX`. The suffix varies by device. Join it and stay connected if the phone warns that the network has no internet access.
2. **Open the camera.** Enter [http://192.168.4.1/cam](http://192.168.4.1/cam) in the browser. Move something in front of the lens to distinguish live video from a still image. The [main page](http://192.168.4.1/) shows the firmware version and camera status.
3. **Join a home network.** From the main page, open **Config → Configure WiFi**, enter the network details locally and submit. Record the camera name shown on the confirmation page. Let the camera restart.
4. **Find it again.** Put the phone back on the home network. Look up the camera in the router's client list, then open `http://<camera-ip>/cam`. Replace `<camera-ip>` with its assigned address. The setup address above applies while connected directly. If supported, `http://<short-name>.local/cam` also works.
5. **Secure the settings.** Set a web password. The initial setup network is open. Keep the camera on a trusted or isolated network, leave the optional unauthenticated TCP console (flag 5) off and avoid port forwarding. Do not assume the settings password also restricts access to every media URL.

| Browser path | Use |
| --- | --- |
| `/cam` | Live viewer and camera controls |
| `/stream` | MJPEG stream for compatible players |
| `/snapshot.jpg` | One JPEG image |
| `/camstatus` | Camera status in JSON |
| `/audio.wav` | Microphone stream, where supported |

The [upstream camera project](https://github.com/pingwiner/bk7252n-camera/tree/4bdac263920d1c1966a483927c47226870fad9d3) describes 640 × 480 MJPEG at 10 frames per second. We did not benchmark the new stream or validate audio, motion capture, microSD recording or operation with the internet disconnected.

## Hardware identification

| Item | Evidence from this unit |
| --- | --- |
| Camera processor | Beken BK7252N, chip ID `7252a` |
| Factory bootloader | `BK7252N_1.0.14` |
| Original operating system | RT-Thread startup marker |
| Image sensor | GalaxyCore GC0329C, identified by successful initialization |
| Physical flash | TH25Q-16HB, 2 MiB (2,097,152 bytes), ID `0x1560EB` in the writer's byte order |
| USB bridge | ESP32-C5-DevKitC-1 onboard CP210x bridge, ESP32 held in reset |
| Host | Windows, PowerShell and Python 3.12 |
| Serial settings | COM3 on this PC, 115200 baud, 8 data bits, no parity, 1 stop bit, no flow control |

Our filtered startup capture received 14,385 bytes and found 13 distinct markers. These four lines settled the hardware choice.

```text
BK7252N_1.0.14
chip id=7252a
0329 id_data:62
GC0329C init finish
```

The log also named GC2145, OV7740 and several other sensors during detection. The final initialization message identified the sensor the factory application actually used. A flash ID alone cannot do that.

## Probe holder and wiring

A printed holder kept needle probes on the small gold pads. We started with ground and camera TX1 to listen. A third probe on RX1 allowed the computer to send bootloader commands. On our camera, with the USB connector pointing down, RX1 was above TX1. Check the silkscreen on other revisions.

With the DevKit components facing you, antenna up and USB connectors down, use the top of the right-hand header (J3). Connect the PC to the board's **USB-to-UART** socket. The other USB socket is connected to the ESP32 itself.

```text
Camera             ESP32-C5-DevKitC-1                  Data direction
GND  ────────────  J3 pin 1   GND                     common reference
TX1  ────────────  J3 pin 2   TX / GPIO11             camera → PC
RX1  ────────────  J3 pin 3   RX / GPIO12             PC → camera
                   J1 pin 2   RST / EN ─── GND        ESP32 held in reset
V+   unconnected   Camera powered separately by its own USB connector
```

**Why TX goes to TX here.** The board labels describe the ESP32's pins. The onboard USB bridge receives on the ESP32 TX line and transmits on its RX line. Holding the ESP32 in reset lets the bridge talk to the camera. With a separate 3.3 V USB-UART adapter, camera TX1 would instead connect to adapter RX and camera RX1 to adapter TX. See the [Espressif header tables](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c5/esp32-c5-devkitc-1/user_guide.html).

We powered down both boards before adjusting probes. The camera battery had been disconnected for this session, so unplugging camera USB could produce a cold start. The power button alone left the processor printing standby messages. Do not copy the battery modification as a routine installation step. Keep disconnected battery leads individually insulated and do not power the camera from the DevKit's 3V3 or 5V header.

## Getting two-way communication

1. **We established a receive path.** Windows recognized COM3. Direct access from the assistant's restricted session failed, so we ran one-line PowerShell commands on the PC. Only one program could own the port at a time. We closed the live monitor before using the writer.
2. **We checked the factory application.** Serial output showed JPEG activity around 20 fps and video processing around 9–10 fps. Audio and motion messages were present. The SD card repeatedly failed to initialize. A local connection attempt reached the camera but encountered a decoding error during authentication. We chose replacement firmware for local browser viewing.
3. **We added RX1.** Two attempts to send `help`, including a slower retry with different line endings, returned normal logging but no command list. Silence from the application console did not establish a bad connection.
4. **We checked the electrical path.** The breadboard and RX1 contact measured about 3.3 V idle. A UART BREAK test was inconclusive. Sending a sustained sequence of zero bytes at 9600 baud gave approximately 3 V → 0.33 V → 3 V on the meter, first at the adapter and then at the needle. This demonstrated a changing signal. We returned to 115200 for the bootloader.
5. **We used the live monitor.** Version 1.0 showed traffic and offered audible contact feedback. Version 1.1 recognized standby. Version 1.2 counted startup banners, checks and replies separately. A cold start finally produced eight replies and the flash ID. This was the first positive two-way result.
6. **We verified startup separately.** An earlier filtered command produced no saved report. The replacement capture recorded byte counts and selected identification markers even when the result was incomplete. It confirmed the bootloader and GC0329C before installation.

## Building the firmware on GitHub

The camera project supplies a patch. The Beken SDK bundles the Linux build toolchain. We used GitHub Actions because the Windows bench PC had neither WSL nor Docker. GitHub compiled the firmware. All serial work happened locally.

- [Build workflow](.github/workflows/build.yml) · [Original workflow commit](https://github.com/drunkducker/A9-camera-use/commit/76125c2256d4de2a268dc5361688ae3d7b78bc8a) · [Successful run #1](https://github.com/drunkducker/A9-camera-use/actions/runs/50396266898)
- [Original ZIP](https://github.com/drunkducker/A9-camera-use/actions/runs/50396266898/artifacts/17268669670) · GitHub lists January 17, 2027 as the artifact expiration date. Sign-in may be required. Use the workflow to rebuild after expiration.

| Build input | Revision from the successful artifact |
| --- | --- |
| Camera port | [pingwiner/bk7252n-camera](https://github.com/pingwiner/bk7252n-camera/tree/4bdac263920d1c1966a483927c47226870fad9d3) · `4bdac263920d1c1966a483927c47226870fad9d3` |
| OpenBeken | [openshwprojects/OpenBK7231T_App](https://github.com/openshwprojects/OpenBK7231T_App/tree/168cba55ea932b2393c86ebf9eeb1f5e665396d7) · `168cba55ea932b2393c86ebf9eeb1f5e665396d7` |
| Berry submodule | [berry-lang/berry](https://github.com/berry-lang/berry/tree/b9ce913d9d43bb296d9604bc0cb4f2f68a6b703f) · `b9ce913d9d43bb296d9604bc0cb4f2f68a6b703f` |
| Beken SDK | [NonPIayerCharacter/beken_freertos_sdk](https://github.com/NonPIayerCharacter/beken_freertos_sdk/tree/f5a64d4cda03bac6d885f4f30c27bbd3435c5e3a) · `f5a64d4cda03bac6d885f4f30c27bbd3435c5e3a` |

### Rebuild and verify

1. In this repository open **Actions → Build A9 camera firmware → Run workflow**. Choose `main`. The workflow also runs when its own YAML file changes on that branch.
2. The Ubuntu 22.04 runner fetches the pinned sources, initializes Berry, applies the camera port and builds version 1.5.6 using the SDK compiler. It checks the UART image size and that the OTA package fits its partition.
3. Download **A9-BK7252N-GC0329-1.5.6** from the run's Artifacts section. Extract it. The archive contains two images, `SHA256SUMS` and `sources.txt`.
4. In the extracted folder, run the following one-line PowerShell command. Compare both results with that run's checksums. A rebuild may produce different bytes even if the version label is unchanged.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\OpenBK7252N_1.5.6_crc.bin','.\OpenBK7252N_1.5.6.rbl' | Format-List Path,Hash
```

| File from run #1 | Bytes | Purpose |
| --- | ---: | --- |
| `OpenBK7252N_1.5.6_crc.bin` | 1,183,744 | UART application image actually written |
| `OpenBK7252N_1.5.6.rbl` | 539,760 | Package for later updates from compatible firmware |
| `A9-BK7252N-GC0329-1.5.6.zip` | 1,165,577 | Download archive only |

<details>
<summary>Verified SHA-256 values for the original download</summary>

```text
a89fa18b7eb416f67041f75dba69f5ae521b2d27df8349d10fed702fbb9faf4e  OpenBK7252N_1.5.6_crc.bin
7544397e8e57cd70b3497ac93958abd3a4e9ae88ffa5d424a3034ba2c39adb48  OpenBK7252N_1.5.6.rbl
98ad633955d40d59f1c091255828b9cff524af8084fe5df218418962a042ed52  A9-BK7252N-GC0329-1.5.6.zip
```

We checked the downloaded archive against GitHub's digest and checked each image against the build log. After removing the interleaved CRC bytes in memory for inspection, we found the expected firmware version, sensor name and HTTP paths. The original image remained unchanged.

</details>

## The Windows installation

**Repository contents.** This repository contains the build workflow and this record. The custom Windows tools listed below were local bench files. Cloning this repository alone will not install them. The [upstream UART writer](https://github.com/pingwiner/bk7252n-camera/blob/4bdac263920d1c1966a483927c47226870fad9d3/tools/uart_write_115200.py) and [upstream installation procedure](https://github.com/pingwiner/bk7252n-camera/blob/4bdac263920d1c1966a483927c47226870fad9d3/docs/HOWTO.md) have different commands and backup behavior.

| Local tool | Role in this session |
| --- | --- |
| `Test-A9Link.ps1` | Early read-only bootloader link and flash-ID check |
| `A9_Live.py` | Live Windows probe monitor and first successful two-way handshake |
| `A9Boot.ps1` | Filtered, receive-only boot identification |
| `monitor_port.py` | Native Windows serial transport and handshake adapted from the monitor |
| `uart_write_115200.py` and `bkutils/` | Local writer and vendor protocol library, adapted for this exact image and chip |
| `flash-result.txt` | Local record of the most recent attempt. Each run reused this filename. |

### Changes that mattered

- **Serial timing.** The early reader waited for individual packets. We tried nonblocking reads, retained split replies and tried bursts of four and seven requests. The final writer used the monitor's native Windows serial handle and individual checks spaced about 2 ms apart. It kept the same COM3 handle through programming.
- **Connection checks.** The final program listened for five seconds before prompting for camera power. It required a recognized reply, the expected flash ID and a confirmed session at **115200 baud**. It checked both flash status registers before erasing. The upstream project warns against changing this bootloader to 921600.
- **Application boundary.** The vendor padding calculation added 256 bytes to a file already aligned to 256 bytes. That would have included the first sector of the OTA area. We corrected the padding calculation and restricted the local command to the original SHA-256, start address and exact byte count.
- **Write checks.** The writer checked erase and write responses, including returned addresses, then compared the device CRC with the image CRC before rebooting. The upstream writer's protection handling leaves flash block protection cleared after programming. We did not independently measure its state after reboot.
- **Offline simulation.** We exercised split packets, missing replies, wrong IDs, partial status reads, premature application startup, CRC failure and a complete simulated write. The simulated erase and write covered 289 sectors inside the intended range. The real run below supplied the hardware confirmation.

### Physical flash map

Addresses are physical SPI flash offsets, inclusive at both ends. The logical application address sometimes shown in boot logs differs because the flash format stores two CRC bytes per 32 data bytes.

| Range | Purpose | During this UART install |
| --- | --- | --- |
| `0x000000–0x010FFF` | Factory bootloader | Outside write range |
| `0x011000–0x131FFF` | Camera application | 289 × 4,096 bytes written |
| `0x132000–0x1DFFFF` | OTA download area | Outside write range |
| `0x1E0000–0x1EFFFF` | Includes RF calibration, settings and variables | Outside write range |
| `0x1F0000–0x1FFFFF` | Device-specific factory data | Outside write range |

### Sequence used on the bench

1. Close all serial monitors. With both boards off, secure the three camera probes and the DevKit reset jumper. Keep the camera USB disconnected.
2. Connect the ESP32's USB-to-UART port to the PC. Confirm the correct COM port. The local command was fixed to COM3 and to the image under `A9Tools\images`.
3. From the local `A9Tools` directory we ran the command below. **It starts a real write automatically after the handshake. It does not make a backup.** It is recorded for this bench only. Do not run it on a working camera just to check status.

```powershell
python -u .\uart_write_115200.py flash-a9 2>&1 | Tee-Object -FilePath .\flash-result.txt
```

4. Keep camera USB unplugged during the five-second wait. Connect camera power only when the program prints **PLUG IN CAMERA USB NOW**. Keep the adapter attached.
5. Leave both power connections and probes undisturbed throughout erase, programming and verification. Wait for the final CRC result. The progress messages below are output, never commands to type.

## What the logs showed

These were separate attempts. The number of checks depends on how long the program waited for power. It is not a target count.

| Attempt | Observation | Interpretation |
| --- | --- | --- |
| Initial live monitor | 4,139 checks, 8 replies, ID `0x1560EB` | Two-way communication established. No write attempted. |
| First status check | 1,921 commands, 0 recognized replies, 0 stalled writes | Opening the port did not establish a bootloader session. |
| Nonblocking checks | 1,005 and 194 checks, 0 acknowledgments | Both attempts saw factory startup. |
| Burst retries | 1,148 and 2,989 checks, 0 acknowledgments | Faster bursts did not resolve the problem. |
| First guarded flash attempt | 159 checks, 356 bytes, 0 acknowledgments | The factory application started. The writer stopped before erase. |
| First native monitor attempt | 1,167 checks, 366 bytes, 0 replies | The program saw the boot banner and RT-Thread. No erase started. |
| **Successful installation** | **957 checks, 8 replies, 740 bytes, ID `0x1560EB`** | **All 289 sectors written. Device CRC matched.** |

We recommended reseating the RX1 contact with power removed before the last attempt. The following run succeeded. The logs cannot isolate the effect of probe contact, timing or power cycling. In particular, zero bytes during the quiet period establishes serial silence only.

### Final result

The successful run recorded zero incoming bytes before the power prompt, followed by a valid bootloader session. The local log ended with these four lines.

```text
289/289 sectors
Verifying CRC
Write Successful
write verified (CRC match)
```

The phone provided a separate check after reboot. The browser displayed a camera image at `192.168.4.1/cam`, and the page footer showed **fw 1.5.6**. The interface showed microphone gain ×8, threshold 120 and a level meter. Motion detection and SD logging were off. The page reported **no SD card**. The displayed 4.16 V / 100% reading came from a USB-powered board with its battery disconnected, so it cannot establish battery charge.

The screenshot confirmed the local camera page and image. It did not establish sustained frame rate, audio playback, home-router connectivity or SD recording. The photo, Wi-Fi details, device identifiers, raw UART logs and any device-specific dumps are excluded from this public record.

### How to read an error

| Symptom | Next action |
| --- | --- |
| COM port unavailable | Close any other monitor or terminal using the port. Check the port number in Device Manager. |
| Boot text or video logs but no acknowledgments | Camera TX1 works in that direction. Power down before checking RX1 contact, common ground and the reset jumper. Confirm a true cold start. |
| Flash ID received but no confirmed session | Stop before erasing. Check stable camera power and the 115200 baud setting. |
| Error after erasing starts or CRC mismatch | Save the log before retrying. Keep the fixture stable. Do not assume the app can boot. Use the UART recovery procedure with a verified matching image. |
| PowerShell says “Unexpected token” or “Verifying is not recognized” | Output was pasted as a command. Check the actual writer log. Typing `Write Successful` can print a word without programming anything. |
| Camera disappears after Wi-Fi setup | Check the router for its new address. The direct setup address may no longer apply. |

## Updates and recovery

- Keep a private copy of the working UART image, OTA package, source revisions and checksums before the Actions artifact expires.
- For a later compatible firmware update, the project documents **Config → OTA** and the `.rbl` file. Check the version and camera image after reboot. We installed this version over UART.
- If the application fails, the retained factory bootloader is the path for another UART installation. The local writer is restricted to this exact build. A new build requires its own validation.
- Reinstalling this build and restoring the vendor firmware are different operations. We saved no factory image for this camera. Never restore another camera's full flash dump because it carries device-specific configuration.

## References

- [Espressif ESP32-C5-DevKitC-1 user guide and headers](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c5/esp32-c5-devkitc-1/user_guide.html)
- [Pinned camera project and credits](https://github.com/pingwiner/bk7252n-camera/tree/4bdac263920d1c1966a483927c47226870fad9d3)
- [Build, Wi-Fi setup, flash layout and recovery guide](https://github.com/pingwiner/bk7252n-camera/blob/4bdac263920d1c1966a483927c47226870fad9d3/docs/HOWTO.md)
- [Camera patch build script](https://github.com/pingwiner/bk7252n-camera/blob/4bdac263920d1c1966a483927c47226870fad9d3/openbk-port/build_camera_fw.sh)
- [Windows serial dependency used during development, pySerial 3.5](https://github.com/pyserial/pyserial/tree/0e7634747568547b8a7f9fd0c48ed74f16af4b23)
