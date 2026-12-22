<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="./assets/readme/hero-en.svg" width="100%" alt="FPGA Face Tracking Fan · Binary mask and two-axis PWM control schematic">
</p>

<p align="center">
  <strong>Multi-Axis Attitude-Controlled Face Tracking Fan System</strong><br>
  2025 National College Students’ Embedded Chip and System Design Competition · National First Prize, FPGA Track
</p>

<p align="center">
  <a href="#hardware-connections"><img src="./assets/readme/device.svg" alt="GOWIN GW5AT-60B"></a>
  <a href="./cam2dvi.gprj"><img src="./assets/readme/hdl.svg" alt="Verilog RTL"></a>
  <a href="#vision-and-control"><img src="./assets/readme/video.svg" alt="DVI 720p60"></a>
  <a href="#control-modes"><img src="./assets/readme/pwm.svg" alt="PWM · 3 × 50 Hz"></a>
</p>

<p align="center">
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/raw/refs/heads/main/assets/demo/fan-demo.mp4"><img src="./assets/readme/demo-en.svg" alt="Download demo · 1080p MP4"></a>
  &nbsp;
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/archive/refs/heads/main.zip"><img src="./assets/readme/download-en.svg" alt="Download main as ZIP"></a>
  &nbsp;
  <a href="./src/top.v"><img src="./assets/readme/source-en.svg" alt="View top.v"></a>
</p>

<p align="center">
  <a href="#hardware-demo">Hardware demo</a> &nbsp;·&nbsp; <a href="#quick-start">Quick start</a> &nbsp;·&nbsp; <a href="#control-modes">Control modes</a> &nbsp;·&nbsp; <a href="#serial-commands">Serial commands</a> &nbsp;·&nbsp; <a href="#hardware-connections">Hardware connections</a> &nbsp;·&nbsp; <a href="#troubleshooting-and-limitations">Troubleshooting</a>
</p>

<details>
<summary><strong>Table of contents</strong></summary>

- [Hardware demo](#hardware-demo)
- [System overview](#system-overview)
- [Quick start](#quick-start)
- [Control modes](#control-modes)
- [Serial commands](#serial-commands)
- [Hardware connections](#hardware-connections)
- [Vision and control](#vision-and-control)
- [Resources and timing](#resources-and-timing)
- [Troubleshooting and limitations](#troubleshooting-and-limitations)
- [Source map](#source-map)
- [Maintenance and credits](#maintenance-and-credits)

</details>

## Hardware demo

The fan tilts as the person in front of it stands up or crouches. A phone can control direction and speed, and a wrist sensor can steer the fan by pitch and yaw.

<p align="center">
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/raw/refs/heads/main/assets/demo/fan-demo.mp4"><img src="./assets/demo/preview.webp" width="800" alt="The prototype tracking a face, responding to Bluetooth commands and mirroring wrist movement"></a><br>
  <a href="https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/raw/refs/heads/main/assets/demo/fan-demo.mp4"><strong>Download the full demo</strong></a> · 02:00 · 1080p · MP4 · 29 MB
</p>

The first 64 seconds cover the design and hardware. Select a still below to see the full image.

| Video still | What to watch | Reproduce it on the board |
| :---: | --- | --- |
| [![Person and DVI tracking overlay](./assets/demo/tracking.jpg)](./assets/demo/tracking.jpg) | **01:04 · Face tracking**<br>Compare the person and fan on the left with the red cross on the right. The yellow box marks the control deadband. | Set `11` and send `j` over [Bluetooth](#bluetooth-remote). See [img_box.v](./src/img_box.v) for localization. |
| [![Phone controls and the two-axis fan](./assets/demo/bluetooth.jpg)](./assets/demo/bluetooth.jpg) | **01:24 · Bluetooth remote**<br>Watch the fan pan, tilt and return to center as the operator taps the direction controls. | Keep `11` and send `k` for manual control. Use `a` through `d` to steer and `e` to center. See [blue.v](./src/cam_ctrl/blue.v). |
| [![Wrist sensor, fan and attitude display](./assets/demo/attitude.jpg)](./assets/demo/attitude.jpg) | **01:42 · Attitude control**<br>Compare the wrist movement with the fan direction and the aircraft model on the laptop. | Set `01` and stream [attitude frames](#attitude-frames) at 115200 baud. [ATK.v](./src/ATK.v) decodes the angles. Pitch drives tilt and yaw drives pan. |

The video shows the complete prototype. This repository contains the Tang Mega 60K FPGA project. The phone interface, wrist sensor firmware and desktop visualizer are separate. A serial terminal can supply the commands and test frames below.

## System overview

The OV5640 supplies the video. The Tang Mega 60K isolates skin-colored regions, estimates a target position and maps it to pan and tilt PWM signals. A third PWM output drives the fan speed controller independently.

**Tracking works best with one person under steady lighting.** The tracker estimates position without identifying the person. Hands or backgrounds close to skin tone can also attract the tracker.

```mermaid
flowchart TD
    CAM["OV5640 · RGB565"] --> BUF["DDR3 frame buffer"]
    BUF --> MASK["Skin mask, median filter and erosion"]
    MASK --> POS["Projection peaks"]
    POS --> DVI["DVI · mask and overlay"]
    POS --> MAP["Coordinate mapping and stepping"]
    MAP --> SEL["Servo mode selection"]
    IMU["Attitude UART · 115200"] --> SEL
    BT["Bluetooth UART · 9600"] --> SEL
    SEL --> AXES["Tilt and pan servos"]
    BT --> ESC["Fan ESC"]
```

| Checkpoint | Expected behavior |
| --- | --- |
| DVI monitor | A red cross marks the estimated position on a binary mask. A yellow rectangle shows the movement thresholds. |
| Bluetooth UART | The FPGA echoes each received byte. |
| Servo lines | With switches at `00`, nominal high times are 1.0 ms for tilt and 1.5 ms for pan. |

## Quick start

Use a Tang Mega 60K, a matching carrier, an OV5640, a DVI monitor and a serial terminal. Disconnect the motor load and check the [pinout and I/O levels](#hardware-connections) before testing.

```sh
git clone https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System.git
cd Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System
```

1. **Open the project.** Load [cam2dvi.gprj](./cam2dvi.gprj) in GOWIN EDA. Check the `GW5AT-60B` device, part `GW5AT-LV60PG484AC1/I0` and [top](./src/top.v) module. The archived build used V1.9.12.
2. **Check the configuration.** Keep `USE_TPG="false"` and `DDR_BYPASS="false"` for camera input. Check the [pin constraints](./src/NEO_DOCK.cst), [timing constraints](./src/TMDS_60HZ.sdc) and IP files. Use the project file list. Importing every Verilog file recursively introduces duplicate `img_box` definitions.
3. **Build the bitstream.** Run Synthesis and Place & Route, then check [timing](#resources-and-timing). Use the freshly generated `impl/pnr/cam2dvi.fs`. The checked-in `impl/` directory contains historical outputs.
4. **Program the board.** Connect over JTAG, scan for the device in Gowin Programmer and load the new bitstream into SRAM. SRAM loses its configuration on power-off. For persistent boot, follow the [board’s flash programming instructions](https://wiki.sipeed.com/hardware/en/tang/tang-mega-60k/mega-60k.html#7-getting-started).
5. **Check tracking.** Verify the center pulses at `00`, then select `11`. Send lowercase `j` at **9600 baud, 8N1**. Move slowly across the camera view and check the red cross and both PWM outputs. Send `k` to return to manual control.

## Control modes

Read the logic levels in the order `{switch1, switch2}`. Check how the physical ON/OFF positions map to these levels on your carrier.

| Switches | Serial input | Servo control |
| :---: | --- | --- |
| `00` | None | Center at 500 for tilt and 750 for pan |
| `01` | Continuous attitude frames | Pitch drives tilt and yaw drives pan |
| `10` | None | Defaults to center because the dedicated camera branch is commented out |
| `11` | Send `k` or keep the power-up default | Manual Bluetooth control with `a` through `e` |
| `11` | Send `j` | Visual tracking from image coordinates |

> [!WARNING]
> **Selecting `00` centers the servos. The fan can keep running.** The ESC takes its command independently from the Bluetooth module. Calibrate the stop point for your ESC and disconnect the motor load during initial tests.

## Serial commands

### Bluetooth remote

Set `rx_blue` / `tx_blue` to **9600 baud, 8N1, no flow control**. Send one lowercase ASCII byte without a newline. For example, `j` is hex `6A`. An echo confirms byte reception. The selected mode determines whether the servos respond.

| Byte | Hex | Action |
| --- | --- | --- |
| `a` / `b` | `61` / `62` | Manual tilt +10 / −10 |
| `c` / `d` | `63` / `64` | Manual pan −10 / +10 |
| `e` | `65` | Reset manual tilt to 500 and pan to 750 |
| `f` / `g` | `66` / `67` | Request ESC +10 / −10, subject to the limits below |
| `h` / `i` | `68` / `69` | Set ESC command to 400 / 560 |
| `j` / `k` | `6A` / `6B` | Select visual tracking / manual control in `11` |

[blue.v](./src/cam_ctrl/blue.v) checks the previous register value. For example, sending `g` at the power-up value of 400 changes it to **530**. Never use `g` as an emergency stop. These values specify pulse widths. Motor speed depends on ESC calibration.

### Attitude frames

Set `rx_atk` / `tx_atk` to **115200 baud, 8N1**. [ATK.v](./src/ATK.v) expects the following bytes. Each angle is a signed little-endian 16-bit integer.

```text
55 55 01 06  Roll_L Roll_H  Pitch_L Pitch_H  Yaw_L Yaw_H
```

The conversion is `degrees = raw × 180 / 32768`. The parser updates after `Yaw_H` without checking a checksum. Roll is decoded but unused by the servos. Stream `55 55 01 06 00 00 00 00 00 00` to check both center pulses.

## Hardware connections

[NEO_DOCK.cst](./src/NEO_DOCK.cst) lists **FPGA package pins**. Use the carrier schematic to locate the headers. Cross TX and RX, connect a common ground and power the servos and motor separately. Verify I/O levels before wiring. In particular, `rst_n` and `cmos_sda` use 1.5 V I/O.

| Top-level signal | FPGA pin | Function |
| --- | --- | --- |
| `clk` | V22 | 50 MHz system clock |
| `rst_n` | AA13 | Active-low reset |
| `switch1` / `switch2` | C15 / E14 | Mode selection in the order `{switch1, switch2}` |
| `rx_blue` / `tx_blue` | F15 / F16 | Bluetooth RX and echo TX |
| `rx_atk` / `tx_atk` | E16 / U15 | Attitude RX and echo TX |
| `pwm_out1` | D19 | Tilt servo |
| `pwm_out2` | C20 | Pan servo |
| `pwm_out` | F19 | Fan electronic speed controller (ESC) |
| `cmos_xclk` / `cmos_pclk` | AA21 / AB20 | Camera reference and pixel clocks |
| `cmos_scl` / `cmos_sda` | AA14 / Y13 | Camera configuration bus |
| `cmos_vsync` / `cmos_href` | Y21 / AB21 | Camera sync signals |
| `cmos_rst_n` / `cmos_pwdn` | Y22 / AB22 | Camera reset and power-down |

<details>
<summary><strong>Camera bus, clocks and IP configuration</strong></summary>

- The OV5640 uses 8-bit DVP. Signals `cmos_db[7:0]` map to `AA20, AA19, T20, N15, R14, R16, P15, P14` in that order. The reference clock is 24 MHz.
- DDR3 uses a 16-bit physical bus. The pixel clock is 74.25 MHz and the TMDS serializer clock is 371.25 MHz.
- The PLL, DDR3, FIFO, frame buffer and DVI blocks use Gowin IP. Some HDL is encrypted and requires compatible tools and licenses. Regenerate from the corresponding `.ipc` files with matching device, port and clock settings.

</details>

## Vision and control

| Stage | Implementation | Source |
| --- | --- | --- |
| Capture and buffering | Pack two 8-bit samples into an RGB565 pixel. Read the DDR3 frame buffer in the display clock domain. | [top.v](./src/top.v) |
| Segmentation | Mark pixels white when both `77 < Cb < 127` and `133 < Cr < 173` hold. | [image.v](./src/image.v) |
| Filtering | The 3×3 median filter requires at least five white pixels. Erosion then requires all nine. | [Median.v](./src/Median.v) · [Erode.v](./src/Erode.v) |
| Localization | Count white pixels per row and every 31st column. Update the peak coordinates when movement exceeds the thresholds. | [img_box.v](./src/img_box.v) |
| Motion | X controls pan and Y controls tilt. Step on `frame_end` with `ANGLE_DELTA=5` internal units. | [cam_ctrl.v](./src/cam_ctrl/cam_ctrl.v) |
| Output | Select the servo source and generate three 50 Hz PWM signals for two servos and the ESC. | [servo_control.v](./src/cam_ctrl/servo_control.v) |

The display timing is `1650 × 750` with `1280 × 720` active pixels at a nominal 60 Hz. Camera frame rate and tracking latency require separate measurements.

<details>
<summary><strong>Pixel arithmetic, projection peaks and movement thresholds</strong></summary>

Expand the RGB565 channels to 8 bits each and compute YCbCr using integer coefficients.

```text
Y  = ( 77R + 150G +  29B        ) >> 8
Cb = (-43R -  85G + 128B + 32768) >> 8
Cr = (128R - 107G -  21B + 32768) >> 8
```

The [3×3 window](./src/matrix_3x3_16bit.v) and [sorting network](./src/sort.v) produce the median. Only `u1_Median` feeds erosion. The active path bypasses `u2_Median`, `Dilate` and `face_box_denoise`.

X is the winning sampled column index times `col_gap`. Y is the row with the largest count. Horizontal and vertical thresholds start at 100 and 60. Each tracks two thirds of its corresponding projection peak and updates when the difference exceeds roughly a quarter of the current threshold. The yellow box shows this deadband and cannot be used to measure face size.

</details>

<details>
<summary><strong>Coordinate mapping, attitude limits and PWM pulse widths</strong></summary>

```text
angle_x = x × 180 / 1280
angle_y = 180 − y × 180 / 720
duty_x  = 490 + angle_x × 600 / 180
duty_y  = 310 + angle_y × 280 / 180
```

The visual controller steps through an internal angle scale, clamps the mapped command and then adds mounting offsets of 80 for X and 100 for Y. Mechanical angles depend on the linkage. The attitude branch computes `500 − Pitch × 4` and `750 + Yaw × 4` with intended limits of 310–590 and 410–1050 respectively.

[PWM_Generator.v](./src/cam_ctrl/PWM_Generator.v) counts at 50 MHz. The 50 Hz period is 20 ms. High time equals `20 ms × command / 10000`, so 500, 750 and 1000 produce 1.0, 1.5 and 2.0 ms respectively.

</details>

## Resources and timing

These figures describe the **2025-11-28** build in the archived [GOWIN V1.9.12 place-and-route report](./impl/pnr/cam2dvi.rpt.txt).

| Resource | Used / available | Utilization |
| --- | ---: | ---: |
| Logic | 10,123 / 59,904 | 17% |
| Register | 6,067 / 60,780 | 10% |
| BSRAM | 56 / 118 | 48% |
| I/O Port | 86 / 297 | 29% |

The corresponding [timing report](./impl/pnr/cam2dvi_tr_content.html#L90-L95) lists 934 endpoints with setup violations and 3 with hold violations. Review clock constraints and clock domain crossings, rebuild and check timing closure for your configuration.

## Troubleshooting and limitations

| Symptom | Check |
| --- | --- |
| No video | Set both `USE_TPG` and `DDR_BYPASS` to `"true"` and rebuild for a test pattern. If it works, restore the defaults and check camera and DDR3 initialization. |
| Black and white video | The default output is a binary mask. For a completely black screen, check lighting, camera configuration and Cb/Cr thresholds. |
| Cross visible but no tracking | Verify `11` and the `j` echo, check that the cross moves with the person and measure the pulses on D19 and C20. |
| No serial echo | Check baud rates, ground, TX/RX wiring, voltage levels and ASCII versus hex transmission. |
| Reversed motion or jitter | Disconnect the load and check orientation, coordinate inversion, step size, offsets and travel limits. |
| No return to center after target loss | `cam_ctrl` sets `face_valid` to 1 internally. It does not receive the flag from `img_box`. |

<details>
<summary><strong>RTL details to check before making changes</strong></summary>

- **Column bounds.** Integer division of `1280 / 31` allocates 41 entries indexed 0–40. The sample at `x=1271` addresses index 41.
- **Frame alignment.** Column scanning starts after frame end, which also triggers coordinate updates. Check frame association, initial values and latency. The 74.25 MHz vision domain and 50 MHz PWM domain lack a complete handshake.
- **Stepping and limits.** Y can overshoot when the remaining difference is smaller than the fixed step. Mounting offsets follow clamping, and the attitude path has unsigned intermediate registers. Verify travel on the actual mechanism.
- **Reset and validity.** The PWM counter does not use `rst`. Both projection peaks must exceed 100 for `img_box` to assert `face_valid`. Automatic recentering cannot rely on this signal in the current wiring.
- **Resolution changes.** Update the camera LUT, display timing, buffer IP, 3×3 window, projection counters and coordinate mapping together.

</details>

## Source map

| Start here | Files |
| --- | --- |
| Project and integration | [cam2dvi.gprj](./cam2dvi.gprj) · [top.v](./src/top.v) |
| Camera and display | [OV5640  register table](./src/lut_ov5640_rgb565_1280_720.v) · [Pixel packing](./src/cmos_8_16bit.v) · [Video timing](./src/vga_timing.v) |
| Segmentation and localization | [image.v](./src/image.v) · [Median.v](./src/Median.v) · [Erode.v](./src/Erode.v) · [img_box.v](./src/img_box.v) |
| UART and attitude | [blue.v](./src/cam_ctrl/blue.v) · [ATK.v](./src/ATK.v) · [Baud rate divider](./src/cam_ctrl/integer_divider.v) |
| Two-axis control | [cam_ctrl.v](./src/cam_ctrl/cam_ctrl.v) · [servo_control.v](./src/cam_ctrl/servo_control.v) · [PWM_Generator.v](./src/cam_ctrl/PWM_Generator.v) |

## Maintenance and credits

- Maintained by [Pengzhan Du](https://github.com/PengzhanDu). When [reporting an issue](https://github.com/PengzhanDu/Multi-Axis-Attitude-Controlled-Face-Tracking-Fan-System/issues), include the board, tool version, switch levels, serial traffic and steps to reproduce it.
- Image processing RTL retains credits to `xianyu_FPGA` and `hanshuo`. Check the applicable terms for the Gowin IP before use or redistribution.
- [Tang Mega 60K board guide](https://wiki.sipeed.com/hardware/en/tang/tang-mega-60k/mega-60k.html) · [Gowin Programmer manual](https://cdn.gowinsemi.com.cn/SUG502E.pdf) · [Gowin development tools](https://www.gowinsemi.com/en/document/main/database/14/)
