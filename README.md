# Microban 30 cm Humanoid Robot with Dynamixel Servos

![Microban humanoid robot standing, front view: black printed body, head and limbs with Dynamixel XL330 servos at every joint](images/cover.png)

Microban is a 30 cm tall humanoid robot that you print on a normal desktop printer. Nineteen ROBOTIS Dynamixel XL330 servos give it six joints per leg, three per arm and a turning head, so it can walk, squat and turn in place. A Raspberry Pi Zero 2 W with an open-source robot hat (IMU, servo bus and audio) runs the control loop at 50 Hz, two 18650 cells in the chest power it, and it charges over USB-C. You flash a ready-made SD card image, join it to your Wi-Fi and drive it from your computer's keyboard or a Bluetooth gamepad.

Remix of [Microban](https://github.com/Rhoban/microban) by Marc Duclusaud (Rhoban team, LaBRI, University of Bordeaux), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Everything the guide refers to is in this repository. The 23 print files are in `print-files/` (the same files as `source/upstream/microban/cad/stl/`, with the optional transport case). The upstream documents the guide points to (`docs/assembly.md`, `docs/printing.md`, `docs/deployment.md`) are in `source/upstream/microban/docs/`, the robot software (`src/`, `Makefile`) is in `source/upstream/microban/`, and the robot hat KiCad and production files are in `source/upstream/elec_RPI_Robot_HAT/`. The ready-made SD card image is not in this repository: download it from the upstream release https://github.com/Rhoban/microban/releases/tag/image.v2.

Microban is a 30 cm humanoid robot with 19 joints. Each leg has six ROBOTIS Dynamixel XL330-M288-T servos (hip yaw, hip roll, hip pitch, knee, ankle pitch, ankle roll), each arm has three (shoulder pitch, shoulder roll, elbow) and one servo turns the head. All servos share one serial bus that starts on a robot hat on top of a Raspberry Pi Zero 2 W. Two 18650 cells in a slide-in battery module power everything, and a USB-C charger in the trunk top refills them. The walking gait is a learned policy that runs on the Pi at 50 Hz; you drive it from your computer's keyboard or a Bluetooth gamepad.

All file paths below are relative to this repository, where the upstream project is mirrored under `source/upstream/`.

### What you need

- The printed parts (section 3): PLA, less than one 1 kg roll.
- Everything in the Bill of Material: 19 XL330-M288-T servos, the Raspberry Pi Zero 2 WH (header already soldered), a 32 GB microSD card, two 18650 cells, the 2 x 18650 holder, the 2S BMS, the USB-C 2S charger module, the KCD1 rocker switch, XT30 connectors, M2 self-tapping screws, M2.5 x 6 screws, plastic washers, steel shims, JST EH crimp terminals, a 4-pin JST EH housing, wire, heat shrink and foam tape.
- The setup tools from the Bill of Material: ROBOTIS U2D2, U2D2 Power Hub and a 5 V 2 A adapter. You need them once, to give every servo its ID.
- The RPI Robot HAT. It is an open-source board by Pollen Robotics, not a shop item. Order it assembled from a PCB assembly service (JLCPCB, PCBWay, Aisler and similar) with the rev D1 production files in `source/upstream/elec_RPI_Robot_HAT/production/` (Gerber zip, BOM csv and placement csv). If the 150 ohm 0402 resistor R33 is out of stock at the assembler, any other 150 ohm 0402 resistor works.
- A USB-C phone charger for charging the robot, and a computer with Linux (or macOS / Windows with WSL) on the same 2.4 GHz Wi-Fi network as the robot.
- Tools: soldering iron, JST crimping tool, digital multimeter, precision screwdrivers, mini hot glue gun, flush cutters and a small file.
- Optional: a Bluetooth Xbox-compatible gamepad, and a strip of rubber sheet for the soles.

### Safety first

- The robot runs from two lithium-ion cells. Use new, genuine, matched cells from a battery dealer, insert them the right way round (check the holder marks) and never short the pack. Insulate every joint in the battery module and the trunk top with heat shrink or hot glue.
- Charge only through the charger module in the trunk top, on a non-flammable surface, and not unattended.
- Microban feeds the servo bus straight from the 2S pack (6.0 to 8.4 V). ROBOTIS rates the XL330 for 3.7 to 6.0 V, and upstream turns off the servos' input-voltage shutdown so that they keep running at pack voltage. This is the upstream design that the walking policy was trained for; expect shorter servo life than at 5 V, and use 5 V only on the setup bench.
- On start the robot switches on torque and moves to its neutral pose. Hold it or stand it on a flat table first, and keep fingers out of the knee and hip joints.
- Shut the Pi down from software (section 10) before you switch the power off, or the SD card can be corrupted.

### 1. Flash the software and join Wi-Fi

1. Download `microban.img.xz` from the image.v2 release of the upstream repository: https://github.com/Rhoban/microban/releases/tag/image.v2. It holds Raspberry Pi OS plus the Microban code.
2. Open Raspberry Pi Imager, choose the device Raspberry Pi Zero 2 W, choose Use custom and pick the `.img.xz` file, then pick your microSD card. When Imager offers OS customisation, choose No: the image is already set up.
3. After writing, take the card out and put it back in your computer. On the boot partition, open `network-config` in a text editor. Replace the country code (for example US), the Wi-Fi name and the Wi-Fi password, and keep the spacing exactly as it is (it is YAML). You can list a second network, such as a phone hotspot, under `access-points`.
4. Use a 2.4 GHz network. The Pi Zero 2 W cannot see 5 GHz networks; force a phone hotspot to 2.4 GHz.
5. Keep the card aside until the robot is assembled. On first boot the Pi needs 1 to 2 minutes to resize its file system and join the network.

### 2. Set the servo IDs

Every servo needs its own ID and the fast bus settings before it goes into the robot. Write the ID on each servo with a marker as you go.

Servo IDs:

| Joint | Left | Right |
|---|---|---|
| Hip yaw | 11 | 21 |
| Hip roll | 12 | 22 |
| Hip pitch | 13 | 23 |
| Knee | 14 | 24 |
| Ankle pitch | 15 | 25 |
| Ankle roll | 16 | 26 |
| Shoulder pitch | 31 | 41 |
| Shoulder roll | 32 | 42 |
| Elbow | 33 | 43 |

The head servo is ID 51.

1. Plug the U2D2 into your computer, connect it to the U2D2 Power Hub and plug the 5 V adapter into the hub. Connect one servo at a time with its cable.
2. Install ROBOTIS Dynamixel Wizard 2.0. In Options select Protocol 2.0, baud rate 57600 and the U2D2 port, then click Scan. A used servo that does not show up can be reset with Recovery (model XL330-M288).
3. For the servo, set and save: ID (from the table), Baud Rate 3 (1 Mbps), Return Delay Time 0, PWM Slope 255, and Shutdown 52 (this clears the input-voltage error bit, see Safety first).
4. Disconnect it and repeat for all 19. To check the full set later, daisy-chain them and scan at 1 Mbps.

### 3. Print the parts

All parts are in `source/upstream/microban/cad/stl/` (STEP versions in `cad/step/`). Print in PLA with 0.12 mm layers and 15 % infill.

| Part | Qty | Part | Qty |
|---|---|---|---|
| foot | 2 | pelvis | 1 |
| tibia_left | 1 | chest | 1 |
| tibia_right | 1 | trunk_top | 1 |
| femur_left | 1 | head | 1 |
| femur_right | 1 | arm_bearing_support | 2 |
| hip | 2 | shoulder | 2 |
| ankle_dbl_block | 2 | humerus | 2 |
| hip_dbl_block_left | 1 | radius | 2 |
| hip_dbl_block_right | 1 | idle_horn | 4 |
| spacer | 4 | idle_cap | 6 |
| board_spacer | 4 | | |

- Print hip, pelvis, arm_bearing_support and shoulder in the orientation that puts the plain-bearing faces flat and smooth, even if it needs more support. Print idle_horn, idle_cap and radius so that the servo mating faces come out clean. The upstream printing guide (`docs/printing.md`) has a picture of every orientation.
- The left and right tibias, femurs and hip blocks differ for cable routing; keep them apart.
- `cad/stl/optional/` holds a two-part transport case.
- Clean the support from the bearing faces and the servo pockets before assembly.

### 4. Make the cables

The servos are daisy-chained. Near the hat the chain splits: one 1-to-2 splitter and one 1-to-3 splitter feed the legs, the arms and the head. The routing diagram in `docs/assembly.md` shows which link gets which cable length.

1. 1-to-2 splitter: cut two of the 180 mm servo cables to make three half-cables of about 50 mm. Solder two of them to the third, wire to matching wire (GND to GND, VDD to VDD, Data to Data). A crossed wire can destroy the servos. Cover every joint with heat shrink.
2. 1-to-3 splitter: the same, with three 50 mm half-cables and one longer half-cable of 120 to 130 mm, so the trunk top can open.
3. Shorter cables: cut a cable to length and re-crimp the free end. Strip 2 mm of insulation, no more. Put a JST EH terminal in the crimper die that fits it (upstream uses a 1.9 mm die): the first crimp grips the insulation, the second crimps the bare wire. Lift the locking tabs of the housing on the cut-off piece with a small screwdriver, pull the old terminals out, and push the three new terminals into the housing in the same order as on the other end.
4. Hat power cable: the hat takes its power through one of its two 4-pin JST EH sockets, where pin 1 is GND and pin 2 is battery + (pins 3 and 4 are the RS-485 data lines and stay empty). Cut a servo cable to about 150 mm and keep the end that still has its plug. A servo cable has three wires: pin 1 GND, pin 2 VDD (power) and pin 3 Data. Lift the housing tabs, take out the GND and VDD terminals and push them into the 4-pin EH housing from the Bill of Material: GND into slot 1, VDD into slot 2. Cut the Data wire off at both ends. The bare GND and VDD ends are soldered in the trunk top (section 8).
5. Check every cable with the multimeter in continuity mode, pin 1 to pin 1, before it goes into the robot.

### 5. Assemble the legs

Use the Onshape assembly linked from the upstream README as your 3D reference for where every part goes.

1. Fix each servo horn to its printed part with M2 x 6 self-tapping screws, and each servo body to its part with M2 x 8 (or the 2.2 x 8 screws from the servo kits). Drive the screws in gently: they cut their own thread in the plastic and strip if forced.
2. Fit the printed idle horns to the back of the servos that need them with M2.5 x 6 screws, and press on the idle caps.
3. Double-servo blocks (ankles and hips): plug in the cable between the two servos and the cable to the next servo first, then slide both servos into the block with a spacer, as shown in `docs/assembly.md` section 3.1. The servos sit too close to plug cables in afterwards.
4. Route the cables through the sockets in the tibias, femurs and hip blocks.
5. At the hips, build each plain bearing: a steel shim, a POM (or nylon) washer, then a second steel shim, sitting in the printed bearing seat.
6. Optional: glue a thin rubber sole under each foot for grip.
7. Fix both legs to the pelvis.

### 6. Assemble the torso, arms and head

1. Build each arm: shoulder, humerus and radius with their servos. The shoulder plain bearings use the same shim, washer, shim stack in the arm bearing supports.
2. Mount the head servo and the head.
3. Fix the torso to the pelvis. Connect the splitter cables to the two hip yaw servos, the two shoulder pitch servos and the head chain, and lead the common end to where the hat sits.

### 7. Build the battery module

1. Put the BMS on the back of the 2 x 18650 holder with double-sided foam tape.
2. Solder the holder's red lead (pack +, 8.4 V when full) to the BMS pad marked B+ or 8.4V, and the black lead (pack -, 0 V) to the pad marked B- or 0V.
3. The BMS also needs the middle of the pack (4.2 V when full). Solder a short wire from the BMS mid-point pad (BM or 4.2V) to the metal contact in the holder where the two cells meet, on the side away from the red and black leads. A small hole melted into the holder with the soldering iron gives you access.
4. Solder the BMS output pads (P+ and P-, or + and - on some boards) to an XT30 plug with short 20 AWG leads.
5. Cover all joints with hot glue. Insert the cells and measure: each cell about 3.6 to 4.2 V, the XT30 output 7.2 to 8.4 V with the right polarity.

### 8. Wire the trunk top

1. File the switch slot until the KCD1 switch snaps in, press it in and bend its pins flat with pliers to save height.
2. Solder the charger module before it touches the PLA part: an XT30 socket to its BAT+ and GND pads (this mates with the battery module), a wire from BAT+ to one switch pin, the power lead of the hat cable to the other switch pin, and the ground lead of the hat cable to the charger GND.
3. Mount the charger with its USB-C socket in the opening, then hot-glue every joint.
4. With the battery connected and the switch on, measure the hat cable: pack voltage, correct polarity. With the switch off it must read 0 V. The charger keeps charging with the switch off.

### 9. Electronics and final assembly

1. Fit the four printed board spacers, plug the robot hat onto the Pi Zero 2 WH header and insert the microSD card.
2. Plug the common ends of the two splitter cables into the hat's two 3-pin servo sockets, and the hat power cable from the trunk top into one of the hat's 4-pin sockets.
3. Slide the battery module into the trunk, join the XT30 plugs and close the trunk top.

### 10. First power-on

1. Stand the robot on a table and hold it. Switch it on. After 1 to 2 minutes, `ping microban.local` from your computer answers (or find the Pi's address in your router).
2. Log in with `ssh user@microban.local`. The image's default password is given in `docs/deployment.md` of the upstream project; change it right away with `passwd`, then `sudo reboot`.
3. On your computer, install uv, clone the upstream repository and add a `microban` host entry (and `microban-ext` for a second network) with the robot's address and user to `~/.ssh/config`. Copy your SSH key with `ssh-copy-id microban`.
4. Run `make setup` from the repository: it copies the code to the robot and installs its Python packages.
5. Run `make voltage` to read every servo's voltage: all 19 must answer. Run `make imu` and tilt the robot to see the IMU respond.
6. Run `make run`. The robot powers its servos and moves to the neutral pose; the control loop runs at 50 Hz. Press `q` or run `make stop` to stop it.
7. Before switching off, always run `make shutdown`, wait 10 to 15 seconds, then flip the switch.

### 11. Drive it

- Keyboard (during `make run`): `v` toggles walking, `h` the head motion, `s` the squat; the arrow keys set forward speed and turning; `x` zeroes the speed; `i` shows the IMU.
- Gamepad: pair an Xbox-compatible controller on the Pi with `bluetoothctl` (power on, agent on, scan on, pair, trust, connect). During `make run` the left stick drives, the right stick turns, A toggles walking and B stops. `make gamepad-headless-enable` makes the robot start from the controller without a computer (hold START), which switches the Pi's Wi-Fi off while the controller is connected; `make gamepad-headless-disable` turns that off again.
- Speed limits (forward 0.7, backward 0.5, sideways 0.3, turning 3.0 in place) are set in `src/constants.py`.
- Charge by plugging a USB-C phone charger into the trunk top.

### Troubleshooting

- A servo does not answer in `make voltage`: check its ID and baud rate in Dynamixel Wizard (1 Mbps after setup) and the cable into it; a re-crimped cable with a terminal in the wrong slot is the usual cause.
- The robot drops all torque during a fall or a fast move: the software cuts power when the summed servo current passes 15 A, before the BMS trips. Pick it up, `make stop`, then `make run`.
- Nothing powers up: check the XT30 polarity, the switch wiring and the pack voltage (below about 6 V the cells need charging).
- `microban.local` never appears: the network is 5 GHz, the `network-config` spacing was changed, or the country code is missing.
- A joint binds: a plain-bearing face still has support remains, or a self-tapping screw is too tight.
- The SD card stops booting after a hard power-off: re-flash the image and always use `make shutdown`.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-microban-humanoid-robot/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=microban-humanoid-robot)
- [Bill of Material (PDF)](docs/Microban%2030%20cm%20Humanoid%20Robot%20with%20Dynamixel%20Servos%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Microban%2030%20cm%20Humanoid%20Robot%20with%20Dynamixel%20Servos%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 21 print files (STL) of the robot plus the two-part optional transport case, unchanged from the original (`transport_case _upper.stl` is named `transport_case_upper.stl` here).
- `source/upstream/microban/` - the Microban repository at commit `d0a128d180ecfce69eaaf31b295a0fce31280bfd`: CAD (STL, STEP and the assembly STEP), documents and photos, the control software, README and the multi-licence `LICENSE`.
- `source/upstream/elec_RPI_Robot_HAT/` - the RPI Robot HAT repository at commit `74c56e26fbec7817a674986337ae7bb3b009a394`: rev D1 KiCad files, production files (Gerber, BOM and placement), README and the Apache-2.0 `LICENSE`. Vendor datasheets and older board revisions are left out; they stay at the original commit.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes and the upstream licence record.
- `images/` - cover image.

## Credits and license

Original design, files, software and photos: Marc Duclusaud (Rhoban team, LaBRI, University of Bordeaux) - Microban, https://github.com/Rhoban/microban (commit `d0a128d180ecfce69eaaf31b295a0fce31280bfd`). Robot hat: Pollen Robotics - RPI Robot HAT, https://github.com/pollen-robotics/elec_RPI_Robot_HAT (commit `74c56e26fbec7817a674986337ae7bb3b009a394`).

Microban print files and CAD (`cad/`): Creative Commons Attribution-NonCommercial-ShareAlike 4.0 (https://creativecommons.org/licenses/by-nc-sa/4.0/); commercial use needs the author's written permission. Microban software: GNU GPL v3. Both full texts are in `LICENSE` (the upstream multi-licence file, also at `source/upstream/microban/LICENSE`). The RPI Robot HAT files are Apache License 2.0 (`source/upstream/elec_RPI_Robot_HAT/LICENSE`).

Changes in this repository: a new build guide (SD image and Wi-Fi, servo IDs, printing, cables, legs, torso, arms and head, battery module, trunk-top wiring, final assembly, first power-on, driving, troubleshooting) and a Bill of Material with US-available parts, every screw, washer and shim size on its own row and the servo setup tools named. The print files are collected in `print-files/`; print files, CAD, software and photos are unchanged.
