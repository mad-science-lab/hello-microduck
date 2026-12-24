*Unofficial English translation of the original README. [中文原文](README.zh-CN.md)*

<div align="center">

# hello-microduck

**Build a MicroDuck step by step**
From buying parts and 3D printing the shell, to soldering the wiring, writing the system and calibrating, one step at a time, with photos for every step.

[**Open the online tutorial →**](https://hello-microduck.pages.dev) ·
[Feetech HD-1910 plan](https://hello-microduck.pages.dev/feetech/) ·
[Local debug tool setup guide](https://hello-microduck.pages.dev/feetech/#local-debug)

[**Download the local debug package (includes backend and Feetech FD) ↧**](https://hello-microduck.pages.dev/downloads/hello-microduck-local.zip)

<img src="docs/img/tool-connect.webp" alt="MicroDuck calibration tool: 3D model on the left, connection steps on the right" width="820">

</div>

> **Unofficial tutorial.** Not affiliated with, and not authorised or endorsed by, the official MicroDuck team at Pollen Robotics. MicroDuck is Pollen Robotics' [open-source project](https://github.com/pollen-robotics/microduck); this repository only contains the author's own build experience and debug tools.

## Contents

- [Choose a plan](#choose-a-plan)
- [The Feetech plan in five steps](#the-feetech-plan-in-five-steps)
  - [Step 1: Gather materials and print](#step-1-gather-materials-and-print)
  - [Step 2: Set servo IDs](#step-2-set-servo-ids)
  - [Step 3: Board, HAT and wiring](#step-3-board-hat-and-wiring)
  - [Step 4: Flash the system and power on](#step-4-flash-the-system-and-power-on)
  - [Step 5: Calibrate with the debug tool](#step-5-calibrate-with-the-debug-tool)
  - [Debug tool features](#debug-tool-features)
- [Shopping list and prices](#shopping-list-and-prices)
- [Mobile app (iOS / Android)](#mobile-app-ios--android)
- [Still in progress](#still-in-progress)
- [Editing this tutorial](#editing-this-tutorial)
- [Third-party materials and attribution](#third-party-materials-and-attribution)

## Choose a plan

| Plan | Status | Notes |
|---|---|---|
| [Feetech HD-1910](https://hello-microduck.pages.dev/feetech/) | Ready to start | Uses Feetech HD-1910 servos instead of the official XL330. The servos are cheap and easy to buy, but assembly has a few more steps |
| [Official XL330](https://hello-microduck.pages.dev/xl330/) | In preparation | The official original build; simpler to assemble |

## The Feetech plan in five steps

The five steps are on one long page. Read them in order; the table of contents and the "Next" buttons jump straight to each section without reloading the page.

| Step | What to do | You'll need |
|---|---|---|
| 1 | [Gather materials and print](#step-1-gather-materials-and-print) | Shopping list, 3D printer |
| 2 | [Set servo IDs](#step-2-set-servo-ids) | TTL debug board, Windows PC |
| 3 | [Board, HAT and wiring](#step-3-board-hat-and-wiring) | Soldering iron, solder, multimeter |
| 4 | [Flash the system and power on](#step-4-flash-the-system-and-power-on) | TF card reader, USB-C cable |
| 5 | [Calibrate with the debug tool](#step-5-calibrate-with-the-debug-tool) | One computer on the same Wi-Fi as the MicroDuck |

> **Read this first:** The Feetech plan uses different servos, so check the HAT version first. The original HAT and Feetech servos have different wire pin orders; the recommended Feetech-compatible HAT can connect directly to Feetech servo cables. If you're unsure about anything, stop and check the labels on the board and the wiring diagram.

---

### Step 1: Gather materials and print

Buy all the parts first, then print the shell. You can start printing before the parts arrive. See the [Shopping list and prices](#shopping-list-and-prices) below.

| Consumables and parts | Notes |
|---|---|
| Shell and structural parts | 3D printed. Print the version fitted for HD-1910 (the Feetech and official XL330 have different outer dimensions) |
| Soft parts | Parts with "soft" in the name, such as the mouth pad, use TPU; the rest use standard rigid filament |
| Colour | Your choice; it doesn't affect function |

<table>
<tr>
<td width="50%" align="center"><img src="site/assets/img/amp2-servo-cables.jpg" alt="AMP2.0 servo interconnect cable spec reference" width="380"><br><sub><b>Servo interconnect cable</b>: Yongcheng Electronics AMP2.0, 100 mm extra-soft silicone 24#, double-ended reversed</sub></td>
<td width="50%" align="center"><img src="site/assets/img/screw-m2-5x6.jpg" alt="M2.5×6 cross recessed pan head flat-tail self-tapping screw" width="380"><br><sub><b>Connecting screws</b>: blackened carbon steel M2.5×6 cross recessed pan head self-tapping; one pack of 100 is enough</sub></td>
</tr>
</table>

> **Unstable cables can also make the duck stutter or fall over.** The cables bundled with the servos can drop signal, so it's recommended to buy separate, reliable interconnect cables. If it stutters, also check the power supply, contacts and bus status.

**Print files:** [View and download the print profile on MakerWorld](https://makerworld.com.cn/zh/models/3289996-hello-microduck-shuang-zu-ji-qi-ya-fei-te-hd-1910#profileId-3888158)

This is a 3MF plate project and can be opened in any slicer that supports 3MF. Check your printer, filament and slicer settings before printing. Detailed print parameter notes will be added later.

### Step 2: Set servo IDs

All 15 servos are on the same wire, and the board tells them apart by their number (ID). New servos ship with the same number, so **change each one's ID before installing it**.

<img src="site/assets/img/lingying-ttl-adapter-a.png" alt="Lingying TTL Adapter(A) debug board for Feetech servo debugging" width="253">

Use the **Lingying TTL Adapter(A)** shown above (you need 1). It connects to the computer via USB and works with the Feetech FD software to set servo IDs.

**How to set them**

First, unzip the official `FD1.9.8.5(250729).7z` in the repository's [tools/feetech/](tools/feetech/README.md) folder. On Windows, run `FD1985-250729/FD.exe`. **The Lingying TTL Adapter(A) works directly with this software.** First confirm the COM port and servo power, then change the IDs one by one as follows. The local SSH backend and FD on Mac / Linux are different programs; the Windows FD package can't be run directly as a macOS app.

1. **Connect only one servo at a time.** Two servos with the same number connected together can't be told apart by the software.
2. Connect the debug board to the computer by USB, and connect the servo to the debug board with the reverse debug cable.
3. Open the Feetech debug software, set the baud rate to 1 Mbps, and search for servos. New servos ship with ID 1.
4. Change the ID to the number in the table below, then write and save.
5. Turn the servo to `2048` (centre). It needs to be centred when you fit the horn in step 3.
6. Label the servo with its ID on a sticker right away, unplug it, and move on to the next one.

**The ID for each servo** (viewed from behind: the MicroDuck faces away from you; "left/right" in this text refers to the robot's own left and right)

|  | Left leg | Head | Right leg |
|---|:---:|:---:|:---:|
| Hip yaw | **20** | Neck fore/aft **30** | **10** |
| Hip roll | **21** | Head nod **31** | **11** |
| Hip pitch | **22** | Head turn **32** | **12** |
| Knee | **23** | Head tilt **33** | **13** |
| Ankle | **24** | Mouth **34** | **14** |

This ID scheme matches the official MicroDuck, and the system and debug tools use it to identify the servos.

**Key figures for HD-1910-C001** (from the Feetech spec sheet)

| Item | Value |
|---|---|
| ID range | 0–253; ships as 1 |
| Communication speed | 38400 bps – 1 Mbps; ships at 1 Mbps |
| Rotation range | 360°, reading 0–4095 |
| Centre | 2048 |
| Per step | About 0.088° |

### Step 3: Board, HAT and wiring

This step covers connecting the camera, soldering the ToF sensor, checking the servo pin order, and finally fitting the servos into the body.

#### 3.1 Connect the camera to the board

Gently lift the latch on the board's ribbon connector, push the ribbon all the way in, then press the latch back down. If a light tug doesn't pull the ribbon out, it's seated correctly.

<div align="center">
<img src="site/assets/img/camera-to-zero3w.webp" alt="Radxa Camera 8M 219 camera connected with a ribbon cable to the Radxa ZERO 3W board" width="360"><br>
<sub><b>Figure 1</b>: camera (left) connected with a ribbon cable to the ZERO 3W board (right)</sub>
</div>

#### 3.2 Solder the ToF sensor

The ToF (VL53L5X) is the "eye" that measures distance, mounted on the head. Use an SH1.0 4P-to-Dupont wire: solder the Dupont end to the ToF module, and plug the SH1.0 end into the HAT board.

<table>
<tr>
<td width="50%" align="center"><img src="site/assets/img/tof-wires-back.webp" alt="Back of the ToF module, with red, black, yellow and green wires soldered to the holes" width="300"><br><sub><b>Figure 2</b>: back, four wires soldered to the four holes at the top</sub></td>
<td width="50%" align="center"><img src="site/assets/img/tof-front.webp" alt="Front of the ToF module, with the black sensor window in the middle" width="300"><br><sub><b>Figure 3</b>: front. The black area in the middle is the sensor window; keep it clean</sub></td>
</tr>
</table>

The six small holes are wired as follows, top to bottom:

| Wire colour | ToF hole | Connects to HAT J5 |
|---|---|---|
| 🔴 Red | VIN | Pin 2 (3.3V) |
| ⚫ Black | GND | Pin 1 (GND) |
| 🟡 Yellow | SCL | Pin 4 (SCL) |
| 🟢 Green | SDA | Pin 3 (SDA) |
| Not connected | INT | — |
| Not connected | LPn | — |

<div align="center">
<img src="site/assets/img/tof-pin-map.webp" alt="Labelled diagram of the six holes on the ToF module" width="440"><br>
<sub><b>Figure 4</b>: ToF six-hole pinout. Only the six small holes are electrical connections; the two large holes are mounting holes</sub>
</div>

> Pin order may differ between module batches, so check it against the text printed on the front before soldering. If LPn isn't wired, the pull-up resistor on the module board handles it.

#### 3.3 Plug the ToF into J5 on the HAT

Plug the SH1.0 end into **J5**. Pin 1 is on the side nearer J6.

<div align="center">
<img src="site/assets/img/hat-j5-pins.webp" alt="Close-up of the J5 connector on the HAT board, with pin positions and wire colours labelled" width="460"><br>
<sub><b>Figure 5</b>: J5 on the HAT board. Pin 1 is on the J6 side (the left side in the image)</sub>
</div>

#### 3.4 Check the servo pin order

The servo and the original HAT define pins 1 and 3 in opposite ways, so the original HAT needs a reverse cable (1 ↔ 3, 2 ↔ 2). **The recommended Feetech-compatible HAT connects according to its own compatible interface. Don't reverse the pins again based on the original table.**

<table>
<tr>
<td width="50%" align="center"><img src="site/assets/img/servo-pinout-spec.webp" alt="Pin definitions from the Feetech HD-1910-C001 spec sheet" width="280"><br><sub><b>Figure 6</b>: servo pinout (Feetech HD-1910-C001 spec sheet)</sub></td>
<td width="50%" align="center"><img src="site/assets/img/hat-servo-pins.webp" alt="The three-pin J13 and J14 connectors on the original HAT" width="340"><br><sub><b>Figure 7</b>: pinout of the original HAT. The boxed connectors are J13 and J14</sub></td>
</tr>
</table>

| Pin | Servo (AMP2.0-3P) | Original HAT (J13 / J14) |
|:---:|---|---|
| 1 | Signal | GND |
| 2 | Power positive (Vcc) | Power positive (+BATT) |
| 3 | GND | Signal |

> **Before powering on, make sure:** switch off the power, and use a multimeter to check the signal, power and GND at both ends of the cable. Product names like "same-direction / reverse" on cables don't replace checking the actual pins. If the signal and GND are swapped, the servo won't respond.

#### 3.5 Wire the bus with the single-J13 scheme

This wiring uses only HAT J13; leave J14 empty. The head and neck servos, both legs, and the IMU are all connected on the same three-wire bus.

<div align="center">
<a href="site/assets/img/single-j13-wiring.png"><img src="site/assets/img/single-j13-wiring.png" alt="MicroDuck single-J13 wiring diagram: from HAT J13, the chain runs from mouth 34 through to 30, then to dxl_hub, which branches to the left and right legs, the IMU and the battery" width="760"></a><br>
<sub><b>Overall wiring diagram</b>: viewed from behind. Left leg 20–24 is on the left of the diagram, right leg 10–14 on the right. HAT pin labels are from the original reference; click to view the original image</sub>
</div>

- **Head and neck:** `J13 → 34 → 33 → 32 → 31 → 30 → dxl_hub`
- **Two legs and IMU:** the HUB connects to the left leg `20 → 21 → 22 → 23 → 24`, the right leg `10 → 11 → 12 → 13 → 14`, and `IMU 200`
- **Battery:** the 2S battery goes through `banana_pcb`, which brings out VIN and GND wires; these connect to the HUB's power input pads

#### 3.6 Install the servos

1. Using the ID table from step 2, install each servo in its matching joint. The sticker number must match the position.
2. Before fitting the horn, confirm the servo is at the `2048` centre, and don't turn the servo shaft while fitting.
3. Route the servo cables according to the overall wiring diagram above, and make sure no joint pinches them.

If you install a servo in the wrong position, it can be fixed: the step 5 debug tool will tell you, and show you how to take it off and turn it back to 2048.

### Step 4: Flash the system and power on

Write the system to the TF card, insert the card into the board, then power it from the correct C port.

1. **Write the system:** insert the TF card into the reader, select the system image in Armbian Imager, choose the correct drive, and only remove the card after writing and verification pass. *(An image adapted to this hardware is still being prepared; see [Still in progress](#still-in-progress).)*
2. **Insert the TF card:** the card slot is on the back of the board. **With the metal contacts facing the circuit board and the printed side facing out**, push it all the way in. See Figure 1 above; the red-grey card sticking out of the lower edge of the board on the right is the TF card.
3. **Power:** the board has two USB-C ports. **Use the one near the TF card, labelled `USB_OTG` and `5V IN`**; that is the power and debug port. The port labelled `USB3` is not for power. The cable must carry data. A charge-only cable won't connect to the computer.
4. **The first boot is slow.** Wait a minute or two.
5. To use a wireless gamepad, connect the MicroDuck to a **5 GHz** Wi-Fi network. 2.4 GHz can interfere with the gamepad (this experience comes from [kissqy's FAQ for the Feetech version](https://github.com/kissqy/Microduck-kissqy/blob/main/docs/MICRODUCK-FAQ.md)).

### Step 5: Calibrate with the debug tool

To calibrate the real robot, first install and start, on your own computer, the debug service that matches the robot firmware. Then open the local address, and the local service connects to the MicroDuck. Every servo is fitted slightly differently; calibration tells the robot where each joint's "centre" is.

**Once the local control console starts, the seven-step calibration wizard goes straight into [SSH real-robot mode](backend/README.md).** The "Try the demo" button at the top right switches the same wizard to simulated data. It supports SSH, raw bus/IMU feedback, one-click switching between calibration and motion modes, direction testing, single-joint and batch calibration, calibration backup and restore, IMU mounting confirmation, releasing torque, and centring a single servo after its horn has been removed. It does **not** include the robot firmware and does **not** enable walking policies.

**Deployment:** fully unzip the [local debug package](https://hello-microduck.pages.dev/downloads/hello-microduck-local.zip), and install Python 3.9+. On macOS, double-click `start.command` (or run `bash start.command`). On Windows, double-click `start.cmd` (requires the Python Launcher). On Linux, run `bash start.command`. The first launch installs Paramiko over the internet, then open <http://127.0.0.1:8098/>. On the home page, enter the robot's SSH address and password (or use a configured key), then click "Connect and read status".

**If the connection fails, first confirm the robot's board is powered on and has finished booting.** Check the LAN connection between your computer and the robot and the robot's current IP, then follow the prompts to check the SSH port, authentication, or robotd. [Connection troubleshooting in the web tutorial](https://hello-microduck.pages.dev/feetech/#ssh-troubleshooting)

The robot must already have a Feetech-version robotd that supports `robot.busStatus` / `robot.busCommand`, with the default socket `/run/robotd.sock`. Writing calibration requires the robot to be in `commissioning` mode, which you can switch to on the page. On the first SSH connection, verify the host fingerprint. Passwords stay only in the local backend's memory; they are not written to the browser or to any file. **This version has only been verified with protocol fixtures and automated tests; it has not yet been acceptance-tested on a real robot.** Check the firmware and the read-only feedback before operating. The camera, ToF, gamepad and walking are not yet connected to this backend.

[Online seven-step preview](https://hello-microduck.pages.dev/tool/) uses the same interface, with simulated demo data only.

**Preview the demo on your own computer:**

```bash
git clone https://github.com/heranhe/hello-microduck.git
cd hello-microduck
python3 build.py
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

On the computer running these commands, open <http://127.0.0.1:8000/tool/>. This is a local demo server and still cannot debug a real robot. Press `Ctrl+C` in the terminal to stop it. For real-robot debugging, see the local deployment instructions above.

<table>
<tr>
<td width="50%" align="center"><img src="docs/img/tool-check.webp" alt="Calibration tool check step: all 15 servos online" width="400"><br><sub><b>Check</b>: all 15 servos online. Any problem is reported directly, with its ID</sub></td>
<td width="50%" align="center"><img src="docs/img/tool-pose.webp" alt="Calibration tool zero-pose step" width="400"><br><sub><b>Set zero pose</b>: follow the screen to position the legs and head. Set one leg at a time, or one servo at a time</sub></td>
</tr>
</table>

The tool has seven steps in total:

| # | Step | What it does |
|:---:|---|---|
| 1 | Connect | Enter the MicroDuck's address and connect to the controller |
| 2 | Check | All 15 servos online. If one has a problem, its ID is named directly |
| 3 | Set zero pose | Position the legs and head and set zero. If a servo is out of range, you'll be told to take it off and turn it back to 2048 |
| 4 | IMU | Hold upright, tilt forward, tilt left, pausing at each position |
| 5 | Camera / ToF (optional) | Confirm the image and distance readings change. Can be skipped separately |
| 6 | Test stand | Let it slowly stand up. For a local deviation, recalibrate just one servo, or fine-tune in 0.1° / 0.5° steps |
| 7 | Gamepad (optional) | Connect the gamepad and learn a few common buttons |

> **The online page is a demo.** The online preview and the local "Try the demo" use simulated data. Calibration and corrections are only kept for the current page session and reset on refresh. **Once the local console starts, it defaults to real-robot mode.** It reads and controls your MicroDuck, so **hold the body steady before operating.**

**The training lab also needs to be installed and started locally first.** See the [microduck-lab-cloud quick start](https://github.com/heranhe/microduck-lab-cloud#quick-start).

- **Local training on Mac M-series CPUs:** Apple Silicon Macs can train supported motions directly on the CPU. No separate NVIDIA GPU is needed, and no Google login is needed. Open the local lab, choose a motion under "Training", and click "CPU training".
- **Google Colab cloud compute:** with your own Google account, you can try the cloud compute in the free tier, including a T4 GPU when available. Choose a compatible task following the project instructions, or [open the training notebook in the Colab web app](https://colab.research.google.com/github/heranhe/microduck-lab-cloud/blob/main/notebooks/microduck_train.ipynb). Free resources and session length are allocated dynamically by Google and are not guaranteed. There is no fixed number of free hours. See the [official Colab FAQ](https://research.google.com/colaboratory/faq.html).

Local and cloud have different available tasks; the lab's motion list is authoritative. The Feetech HD-1910 and the official XL330 each need their corresponding simulation and control parameters.

### Debug tool features

Below are the interface and usage for each step of the tool. Screenshots come from the demo (simulated data). You can click the step bar at the top. Clicking a step that isn't unlocked yet opens a dialog telling you what's missing from earlier steps, and takes you there to complete them.

#### 1–3 Connect, check, set zero pose

- **Connection demo:** keep the example address `radxa@microduck.local`, leave the password empty, and click "Simulate connection". The demo sends no SSH request. For a real connection, use real-robot mode in the local console.
- **Check:** reads the ID and current position of the 15 servos. When all are online, it shows "All servos online". If something is wrong, it names the ID directly. Click a servo on the model or its number to highlight it on its own; the rest turn semi-transparent.
- **Set zero pose:** position the left leg, right leg and head as shown on screen, then click "Set zero". You can set a whole section at once, or expand it and set servos one by one. If a servo was turned during assembly beyond the joint's range, the tool will tell you to take it off, turn it back to `2048`, and reinstall it.

#### 4 IMU

<img src="docs/img/tool-imu.webp" alt="IMU calibration: lean forward, MicroDuck leaning forward as a whole and pausing" width="720">

There are three steps: upright, tilt forward, tilt left. For each one, pose the robot as prompted and pause; the tool records one reading. This must be done after the zero pose is set.

#### 5 Camera and ToF (optional)

<img src="docs/img/tool-sensors.webp" alt="Camera and ToF: landscape camera image on the right, confirmation buttons below, and an 8×8 ToF depth matrix" width="720">

- **Camera:** a landscape 1280×720 image. Below it are "Image OK" and "Problem" buttons. Check that the picture is clear and the up/down orientation is correct.
- **ToF:** on the right is an 8×8 depth matrix. Colours run from warm to cool, showing near to far; `x` means no reading. First make sure nothing blocks the front, then hold your hand about 10 cm in front of the mouth. If the distance reading drops, the wiring is correct.
- The two items are recorded separately. You can pass one and skip the other, or click "Skip unchecked items and continue". This step is not required for the test stand, and you can come back to it from the completion page.

#### 6 Test stand

<img src="docs/img/tool-try.webp" alt="Test stand: after pressing stand up, the MicroDuck slowly enters the standing pose over 2 seconds" width="720">

- Hold the MicroDuck steady and click "Stand up". It slowly enters the standing pose over 2 seconds. To check first that a particular servo turns in the right direction, expand "Test one servo first". This is optional.
- If the stance doesn't match the model on screen, choose "Has deviation", then select a joint or section:
  - **Small deviation:** fine-tune a single joint in 0.1° or 0.5° steps, up to ±3° per servo. Click "Try" first; if the result looks right, click "Save". After saving, test-stand again.
  - **Wrong zero pose, or the parts were taken apart and reassembled:** recalibrate that servo, or set the zero pose for the whole section again. Only the selected joint is replaced; the results for the other 14 servos are kept.
- "Review joints / fine-tune existing calibration" lets you skip the flow and go straight to viewing the joints.

#### 7 Gamepad (optional)

<img src="docs/img/tool-pad.webp" alt="Gamepad: 3D gamepad model and Start connection button, with the MicroDuck in a walking pose on the left" width="720">

Put the gamepad into pairing mode and click "Start connection". The indicator should blink quickly, which means it's working. Once connected, learn a few common buttons. If you don't use a gamepad, click "Skip, later".

> In the demo, the calibration, fine-tuning and check results are only kept for the current page session and reset on refresh. If you refresh while there are unsaved fine-tunes, you'll be prompted first. The full interaction rules are in [docs/calibration-interaction.md](docs/calibration-interaction.md).

---

## Shopping list and prices

The parts and quantities one MicroDuck needs are listed below. Prices are for reference only; check the shop's current price and specs. Shipping is not included. Cable quantities are estimates based on the reference counts in the tables.

### 1. Core hardware

| Part | Quantity needed | Reference unit price | Reference amount |
|---|---:|---:|---:|
| Feetech HD-1910-C001 servo | 15 | ¥83.00 | ¥1,245.00 |
| Radxa ZERO 3W 2GB controller | 1 | ¥309.00 | ¥309.00 |
| MicroDuck Robot HAT (recommended Feetech-compatible version) | 1 | ¥120.00 | ¥120.00 |
| 32GB TF card | 1 | ¥73.00 | ¥73.00 |
| **Subtotal** | | | **¥1,747.00** |

### 2. Sensors and audio

| Part | Quantity needed | Reference amount |
|---|---:|---:|
| VL53L5X V2 ToF ranging module | 1 | ¥49.50 |
| 3525 cavity speaker (4Ω 3W) | 1 | ¥3.08 |
| Camera module (Radxa Camera 8M 219, with ribbon cable) | 1 | ¥119.00 |
| IMU module | 1 | Included in the PCB kit below |
| **Subtotal** | | **¥171.58** |

### 3. Circuit boards and connection cables

| Part | Quantity needed | Reference amount |
|---|---|---:|
| IMU + HUB + battery wiring PCB kit (includes IMU, dxl_hub, banana_pcb) | 1 set | ¥89.00 |
| 5264-3P to AMP2.0 reverse debug cable (for setting IDs) | 1 | ≈ ¥3.00 |
| SH1.0 4P to female Dupont cable, 20 cm (for the ToF) | As needed (reference: 5) | ¥4.80 |
| AMP2.0-3P servo interconnect cable (recommended to buy separately) | Depends on routing (reference: 16) | ≈ ¥25.76 |
| **Reference subtotal** | | **≈ ¥122.56** |

Interconnect cables are estimated at a reference unit price of ¥1.61 × 16. Actual lengths and quantities depend on routing.

### 4. Mechanical structure and fasteners

| Part | Quantity needed | Reference amount |
|---|---:|---:|
| 6700 bearing | 3 (check against the CAD BOM) | |
| ET2216 bearing | 11 (check against the CAD BOM) | |
| Bearings total | 14 | ¥41.00 |
| M2.5×6 cross recessed pan head self-tapping screw | 1 pack (100 pcs) | To be added |
| 3D printed structural parts | 1 set | Not counted |
| **Known subtotal** | | **¥41.00** |

Bearing models and quantities should be checked against the CAD BOM for the HD-1910 fit.

### 5. Essential debug tools

| Tool | Quantity needed | Use | Reference amount |
|---|---:|---|---:|
| Lingying TTL Adapter(A) debug board | 1 | Servo ID assignment, parameter configuration, debugging | ¥31.00 |

### Summary

| Category | Reference amount |
|---|---:|
| 1. Core hardware | ¥1,747.00 |
| 2. Sensors and audio | ¥171.58 |
| 3. Circuit boards and cables | ≈ ¥122.56 |
| 4. Mechanical structure and fasteners | ¥41.00 |
| 5. Essential debug tools | ¥31.00 |
| **Total of listed items** | **≈ ¥2,113.14** |

> Estimated from the 15 servos needed for the build, the ¥119 camera and the reference cable quantities in the tables; shipping not included. Screws, printing materials, the battery and other unpriced items are not yet included. You also need a TF card reader, a soldering iron, solder and a computer.

### Recommended boards

The author recommends buying the **HAT, IMU adapter board and banana power board (banana_pcb)** from the same shop. The listing title is "microduck open-source robot duck kissqy open-source repo same-model HAT plus IMU to DXL kit". Choose the **Feetech-compatible version**: it connects directly to Feetech servo cables, the R33 resistor has been optimised, and the speaker plugs in directly. [Taobao link ↗](https://e.tb.cn/h.jRVOJbCVQ9ESt2i?tk=dURX6YsSy3l)

## Hello firmware preview

[R3 V360 installation and build](firmware/V360.md) combines the 0.23.2 camera service with Hello's original calibration interface and pixel correction, and can be installed onto an R3 system card.

[Firmware build and usage notes](firmware/README.md) cover the startup-configuration write fix, a unified default password, and the camera's actual pixel calibration, which is saved and applied on the board. [Firmware downloads](https://github.com/heranhe/hello-microduck/releases) are on the Release page. New images still need to be flashed to real cards and tested with repeated reboots on real hardware.

## Mobile app (iOS / Android)

The mobile app source code is maintained in the [`mobile/`](mobile/README.md) directory (built with Flutter, supports iOS and Android). It talks directly to compatible firmware over Bluetooth, WebRTC and SSH, and supports motion control, real-time 3D posture, calibration, live sensor and camera video, and R3 V360 (free exploration, laser tracking, M4 panel).

For iOS on-device deployment and local signing setup, see the [iOS on-device deployment notes](mobile/docs/iOS真机部署注意事项.md). Before building, copy `mobile/ios/Flutter/Signing.xcconfig.example` to `mobile/ios/Flutter/Signing.xcconfig` and fill in your own Apple Team ID. That file is ignored by `mobile/.gitignore`; do not commit it to the repository.

## Still in progress

- [x] Publish the Feetech HD-1910 3MF plate on MakerWorld
- [ ] Print parameter notes
- [ ] System image and download link for this hardware
- [ ] Screw prices; bearing counts for the build (check against the CAD BOM)
- [ ] Real-robot acceptance testing of the local debug backend; camera, ToF and gamepad integration
- [ ] Tutorial for the official XL330 plan

## Editing this tutorial

Page content lives in `src/pages/`. After editing, run:

```bash
python3 build.py
```

To preview locally, then open <http://localhost:8000>:

```bash
python3 -m http.server 8000 --directory site
```

```text
hello-microduck/
├── build.py              Generates the site: wraps page content in the header, step navigation and footer
├── src/
│   ├── style.css         Site styles
│   └── pages/            Content of each page
├── tool/
│   └── calibration.html  Debug tool (single file)
├── backend/              Real SSH backend and local UI
├── firmware/             Hello firmware and R3 V360 add-on package
├── mobile/               Mobile app (Flutter, supports iOS / Android)
├── tools/feetech/        Official FD software package, licence, Lingying operating steps
├── start.command         macOS / Linux launcher
├── start.cmd             Windows launcher
├── docs/                 Design notes and README images
└── site/                 Generated site; deploy this directory directly
    └── assets/img/       Tutorial photos (location and other metadata removed)
```

To deploy to Cloudflare Pages, set the output directory to `site`; no build command is needed. Local deployment regenerates the site first, then uploads it to <https://hello-microduck.pages.dev>:

```bash
npm ci
npm run deploy
```

This requires Wrangler to be logged in and to have Cloudflare Pages write permission. This project uses direct upload; pushing to GitHub does not trigger a deployment automatically.

## Third-party materials and attribution

- The MicroDuck 3D model, joint ranges, colour scheme and ground grid algorithm in the debug tool come from [pollen-robotics/microduck-simulator](https://huggingface.co/spaces/pollen-robotics/microduck-simulator) and [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck), Apache-2.0.
- The gamepad 3D model in the debug tool is based on "[Xbox Elite Controller](https://sketchfab.com/3d-models/xbox-elite-controller-32aad0ff25f7446b8afe649ea3cc9e43)" by [Rusfort](https://sketchfab.com/Rusfort), [CC-BY-4.0](http://creativecommons.org/licenses/by/4.0/). The rear paddles and the transparent outer cover over the buttons were removed, and the texture and logos on the buttons were removed.
- Three.js 3D rendering library (MIT); fonts Anton and Noto Sans SC (SIL OFL).
- The original Feetech FD 1.9.8.5 archive comes from the [FTServo official repository](https://gitee.com/ftservo/fddebug), MIT. The licence is kept at [tools/feetech/LICENSE](tools/feetech/LICENSE). The backend calls SSH via Paramiko (LGPL-2.1); dependencies are used under their own licences.
- Figure 6 is cropped from the Feetech HD-1910-C001 product spec sheet; Figure 7 is cropped from the Robot HAT PCB project.
- The experience of "using 5 GHz Wi-Fi to avoid interference with the gamepad" comes from [kissqy/Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy).
- Names that appear in the text, such as MicroDuck, Xbox, Feetech and GameSir, belong to their respective owners and are used only to indicate compatibility.

## License

- **Code** (debug tool, local backend, build scripts, tests): [Apache License 2.0](LICENSE), consistent with the upstream [pollen-robotics/microduck](https://github.com/pollen-robotics/microduck).
- **Tutorial content** (text, photos taken by the author, tool screenshots): [CC BY 4.0](LICENSE-CONTENT.md). Reproduction, adaptation and commercial use are all allowed, as long as you credit the source.
- **Third-party files** are used under their own licences and are outside the two items above. For the list, see [LICENSE-CONTENT.md](LICENSE-CONTENT.md#不在-cc-by-40-范围内的文件).
