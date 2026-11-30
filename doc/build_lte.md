# SolarTerm LTE enclosure

SolarTerm LTE is a handheld SolarOS terminal with a 400 × 300 monochrome
e-paper display, LTE data, GNSS, and a detachable wired keyboard. The left
jog dial sends Up and Down and doubles as the board's KEY button when pressed.
The rear opening gives access to the 18650 cell.

<img src="lte/solarterm-lte.jpg" alt="SolarTerm LTE running SolarOS with the Tab5 keyboard docked" width="460">

## Parts

- Waveshare ESP32-S3-SIM7670G-4G V2.0 development board ([board documentation](https://docs.waveshare.com/ESP32-S3-SIM7670G-4G))
- Waveshare 4.2-inch monochrome e-paper SPI module, V2/rev. 2.2 with SSD1683 ([display documentation](https://www.waveshare.com/wiki/4.2inch_e-Paper_Module_Manual))
- M5Stack Tab5 Keyboard (A164) and a 2 × 5, 2.54 mm female socket for the dock
  ([keyboard schematic](https://docs.m5stack.com/en/tab5/Tab5_Keyboard#schematics))
- Rotary encoder with push switch, 8 mm threaded neck, and thin mounting nut
- LTE whip antenna and SMA bulkhead pigtail, plus a 25 × 25 × 9 mm GNSS patch antenna
- 3.7 V 18650 cell that fits the board's holder, and a data-capable USB-C cable
- Active SIM with a data plan for LTE and an optional FAT32 microSD card
- Hookup wire, thin nonmetallic adhesive for the GNSS patch, and an M2 nylon
  screw to retain the keyboard socket
- Four M2 × 4 mm board screws and four M2.5 × 3.5 mm display screws suitable
  for plastic
- Two M2.5 × 14 mm and two M2.5 × 18 mm countersunk case screws

## Print the enclosure

| Part | STL | Build face |
| --- | --- | --- |
| Chassis | [01-profiled-chassis.stl](../stl/lte/01-profiled-chassis.stl) | Flat mating rim |
| Display frame | [02-display-frame.stl](../stl/lte/02-display-frame.stl) | Outer face |
| Left jog dial | [03-left-jog-dial.stl](../stl/lte/03-left-jog-dial.stl) | Outer face |

Print each part in PETG or ASA with a 0.4 mm nozzle and 0.20 mm layers. Use
five walls for the enclosure and enable supports for the chassis and frame,
especially around the encoder and connector openings. Clear the clip channels,
case screw recesses, port notches, and 8.36 mm encoder opening. Check that the
encoder's exposed thread can engage your nut. The model leaves 1.65 mm.

[Editable SolidCraft model](../solidcraft/solarterm_lte.sc) ·
[CAD assembly preview](lte/assembly-preview.jpg)

## Wiring

Wire with USB and the cell disconnected. The header positions below follow
the Waveshare board's P2/P3 numbering. Power both the display and the keyboard
from 3.3 V and share ground.

| Peripheral | Signal | Waveshare board |
| --- | --- | --- |
| Display and keyboard | VCC / GND | 3V3 on P2 pin 1 / GND on P2 pin 3 |
| Display | CLK | GPIO7, P2 pin 10 |
| Display | DIN | GPIO8, P2 pin 11 |
| Display | CS | GPIO9, P2 pin 12 |
| Display | DC | GPIO10, P2 pin 13 |
| Display | RST | GPIO11, P2 pin 14 |
| Display | BUSY | GPIO12, P2 pin 15 |
| Tab5 keyboard | SDA | GPIO15, P2 pin 8 |
| Tab5 keyboard | SCL | GPIO16, P2 pin 9 |
| Tab5 keyboard | INT | GPIO14, P2 pin 17 |
| Jog dial | Up | GPIO41, P3 pin 4 |
| Jog dial | Down | GPIO40, P3 pin 5 |
| Jog dial | Push (KEY) | GPIO39, P3 pin 6 |
| Jog dial | Common ground | GND on P3 pin 1 |

Set the board's DIP switches to **CAM OFF, HUB ON, 4G OFF, USB OFF**.
SolarOS switches the modem's power rail through GPIO21.

## Assembly

### 1. Fit the jog dial and keyboard socket

Solder the encoder leads, then lower the encoder into the side pocket and
slide its shaft out through the wall. Tighten its thin nut from the outside,
then fit the printed dial.

![Jog dial fitted into the open chassis next to the GNSS antenna pocket](lte/build-jog-dial.jpg)

Lower the keyboard socket into its recess and slide it toward the dock until
it reaches the stop. Fit the M2 nylon keeper. Check the connector orientation
against the Tab5 schematic before soldering its leads. Glue in only after the keyboard functions properly.

![Keyboard dock and its recessed socket](lte/build-keyboard-socket.jpg)

### 2. Install the board and antennas

Fit the SMA bulkhead after lowering the board into the chassis. Guide USB-C
and the power switch into their open notches and secure the board with the
four M2 × 4 mm screws. Connect the LTE pigtail to the modem's main antenna
connector and fit the whip. Bond the GNSS patch in its pocket and connect it
to **GNSS** _(depending on the length of the provided cable an extension might be necessary)_. Route both leads clear of screw posts, the case joint, and the cell opening. Insert the SIM and the microSD while the board is exposed.

![Waveshare board and antennas installed in the chassis before closure](lte/build-wired-chassis.jpg)

### 3. Install the display and test

Fasten the display to the inside of the frame through its four PCB holes
using the M2.5 × 3.5 mm screws. Connect the display harness and dock the
keyboard. With the enclosure open, [install SolarOS](#install-solaros) over
USB and check the display, keyboard, and jog dial.

![Display PCB in the frame next to the chassis and board](lte/build-display-frame.jpg)

![Open SolarTerm LTE powered over USB for a bench test](lte/build-bench-test.jpg)

### 4. Close the enclosure and fit the cell

Disconnect USB. Lower the display frame so its tongues close the tops of the
port notches without pinching the wires. From the rear, fit the two
M2.5 × 14 mm screws at the keyboard end and the two M2.5 × 18 mm screws at
the other end. Fit the 18650 with the polarity marked on the holder.

The keyboard latches onto the bottom edge with its original clips. After successful initialization the keyboard remains hot-pluggable.

| Closed chassis | Front check | Rear check |
| --- | --- | --- |
| ![Rear of the closed enclosure before the cell is inserted](lte/build-closed-chassis.jpg) | ![Finished assembly with the keyboard attached](lte/build-front-check.jpg) | ![Rear of the assembled unit with the 18650 and keyboard fitted](lte/build-rear-check.jpg) |

## Install SolarOS

Build this profile from source. Follow the tool setup in the
[SolarOS quick start](https://solar-os.eu/quick-start.html#build-and-flash-from-source).
Use the SolarOS `v.4.19.0` tag for a reproducible build.
The supplied [board manifest](../firmware/waveshare_esp32_s3_sim7670g_4g_epaper.toml)
assigns the Tab5 interrupt to GPIO14 and reserves GPIO39–41 for the jog dial.
Use it with the Waveshare 4G PlatformIO environment.

From a SolarOS source checkout alongside this `solar_term` repository, copy
the manifest into SolarOS's `boards/manifests/` directory. Then connect the
board with a data-capable USB-C cable and run:

```sh
cp ../solar_term/firmware/waveshare_esp32_s3_sim7670g_4g_epaper.toml boards/manifests/
SOLAR_OS_BOARD=waveshare_esp32_s3_sim7670g_4g_epaper \
  pio run -e waveshare_esp32_s3_sim7670g_4g -t upload
```

SolarOS attaches the display and Tab5 keyboard automatically. Type at the
shell to check the keyboard, turn the dial to check Up and Down, and use
the board's **BOOT** button to wake it from system sleep.

For LTE, enter your carrier's APN in the `modem` settings and connect. Use
`modem status modem0` to check registration and PPP state. Disconnect PPP
before using the modem for GNSS. See the
[SolarOS networking manual](https://solar-os.eu/docs/manual/network.html).

## Finished build

| Jog dial and antenna | Keyboard detached | Side profile |
| --- | --- | --- |
| ![SolarTerm LTE showing the left jog dial with the antenna upright](lte/finished-jog-dial.jpg) | ![SolarTerm LTE held in portrait with the keyboard detached](lte/finished-keyboard-detached.jpg) | ![Side view of the enclosure held with the keyboard detached](lte/finished-side-profile.jpg) |

:warning: There is no OTA support, the named device will be added only if there is community interest.
