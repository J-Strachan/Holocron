---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject: Robotics
---

# Stage 2: Field Rover Node & Tri-Color e-Paper Badge (CircuitPython 11)

> [!info] Learning Objectives & Competency Focus
> In Stage 2, you move from workstation Python onto real robotics hardware: the **Adafruit Feather RP2040 RFM95** stacked with the **Adafruit 2.9" Tri-Color eInk / ePaper Display FeatherWing (`SSD1680`)**.
>
> Using **CircuitPython 11**, you will build an autonomous **Field Rover Waypoint & Telemetry Badge**. Your firmware will sequentially read `/waypoints.txt` directly from the Feather's onboard `CIRCUITPY` flash drive (no SD card required!), parse comma-delimited coordinates, evaluate compound safety rules (`and`, `or`, `not`), drive the **Black / White / Red Tri-Color e-Paper Display** and **RFM95 LoRa packet radio**, and append mission logs to `/mission_log.txt`.
>
> **Duration:** 2 Weeks  
> **Language:** CircuitPython 11.x  
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `3.2`, `4.2`, `4.3`, `4.4`, `5.1`, `5.2`, `5.3`, `6.1`, `6.2`, `6.3`, `6.4`, `6.5`

---
### Step 0: Clone the repository

Follow the instructions here to [[Clone]] your [[Repository]]:

[[Robotics Project 1 - Clone Repository]]

---
## Part 1: How-To Guide

### Prerequisites & Hardware Setup

1. **Hardware Stack:**
   * `Adafruit Feather RP2040 RFM95` running **CircuitPython 11.x**, stacked onto the `Adafruit 2.9" Tri-Color eInk / ePaper Display FeatherWing (SSD1680, 296×128 pixels)`.
   * Ensure the **3 onboard tactile buttons** on the edge of the 2.9" e-Paper FeatherWing are accessible:
     * **Button A** (`board.D5` — Cycle Waypoint)
     * **Button B** (`board.D6` — Toggle Low-Battery / Hazard Fault)
     * **Button C** (`board.D11` — Transmit Radio Packet & Update e-Paper Badge)
2. **Software & Libraries (`CIRCUITPY` Drive):**
   * Connect the Feather RP2040 RFM95 via USB-C so the **`CIRCUITPY`** USB flash drive appears on your workstation.
   * Confirm the `/lib` folder on `CIRCUITPY` contains the **CircuitPython 11.x** `.mpy` libraries: `adafruit_ssd1680.mpy`, `adafruit_display_text/`, and `adafruit_rfm9x.mpy` (provided by your teacher).
   * Open the `CIRCUITPY` drive in **VS Code** alongside the **Serial Monitor** (at `115200` baud) to view `print()` output and the CircuitPython 11 REPL.

---

### Step 1: Clarify Specifications & Design Algorithm (`PC 1.1, 1.2, 6.1`)

Before coding:
1. Confirm the required e-Paper badge layout (Black header banner, Waypoint Name, GPS/Grid Coordinates, and **RED** Critical Hazard Alert) with your teacher ("required personnel").
2. Complete your specification sign-off table and pre-code flowchart in [[Robotics Stage 2 Tutorial Verification]].

---

### Step 2: Create the Input Data File (`/waypoints.txt`) on `CIRCUITPY`

1. In VS Code, create a plain text file named `waypoints.txt` directly in the root of your `CIRCUITPY` drive (`CIRCUITPY/waypoints.txt`).
2. Paste in the 3 comma-separated rover mission waypoints (`WAYPOINT_NAME,GRID_X,GRID_Y`):

```text
BASE-CAMP,10,25
CRATER-RIM,145,88
SOLAR-ARRAY,210,12
```

3. Save `waypoints.txt` (`Ctrl + S`).

---

### Step 3: Set Up the Provided Hardware Boilerplate in `code.py`

Open `CIRCUITPY/code.py` in VS Code and paste in the **Provided Hardware Boilerplate** below (compatible with **CircuitPython 11**, using `fourwire.FourWire` and `epd.root_group`). This boilerplate initialises the SPI bus, the **2.9" Tri-Color SSD1680 e-Paper display** (Black, White, and Red channels), the **RFM95 LoRa radio**, and the **3 onboard e-Paper FeatherWing buttons (`D5`, `D6`, `D11`)**, wrapping them into clean helper functions.

```python
import time
import board
import busio
import digitalio
import displayio
import fourwire
import terminalio
import adafruit_ssd1680
import adafruit_rfm9x
from adafruit_display_text import label

# ================= PROVIDED HARDWARE BOILERPLATE =================
displayio.release_displays()
spi = busio.SPI(board.SCK, MOSI=board.MOSI, MISO=board.MISO)

# 2.9" Tri-Color e-Paper FeatherWing Pins (SSD1680 - 296x128)
epd_cs   = board.D9
epd_dc   = board.D10
display_bus = fourwire.FourWire(spi, command=epd_dc, chip_select=epd_cs, baudrate=1000000)
time.sleep(1)
epd = adafruit_ssd1680.SSD1680(
    display_bus, width=296, height=128, rotation=270, highlight_color=0xFF0000
)

# RFM95 LoRa Radio Setup (915 MHz Australia ISM Band)
rfm_cs  = digitalio.DigitalInOut(board.RFM_CS)
rfm_rst = digitalio.DigitalInOut(board.RFM_RST)
rfm95   = adafruit_rfm9x.RFM9x(spi, rfm_cs, rfm_rst, 915.0)

# Onboard Tactile Buttons on the 2.9" e-Paper FeatherWing (Active LOW)
btn_next = digitalio.DigitalInOut(board.D5)
btn_next.switch_to_input(pull=digitalio.Pull.UP)

btn_fault = digitalio.DigitalInOut(board.D6)
btn_fault.switch_to_input(pull=digitalio.Pull.UP)

btn_publish = digitalio.DigitalInOut(board.D11)
btn_publish.switch_to_input(pull=digitalio.Pull.UP)

def read_buttons():
    if not btn_next.value:
        time.sleep(0.2)
        return "NEXT"
    if not btn_fault.value:
        time.sleep(0.2)
        return "FAULT"
    if not btn_publish.value:
        time.sleep(0.25)
        return "PUBLISH"
    return "NONE"

def transmit_radio_telemetry(message_text):
    rfm95.send(bytes(message_text, "utf-8"))
    print("RFM95 TX ->", message_text)

def update_tricolor_epaper(title, coords_text, status_text, is_red_alert):
    group = displayio.Group()
    # White background
    bg_bitmap = displayio.Bitmap(296, 128, 3)
    palette = displayio.Palette(3)
    palette[0] = 0xFFFFFF  # White
    palette[1] = 0x000000  # Black
    palette[2] = 0xFF0000  # Red
    bg_tile = displayio.TileGrid(bg_bitmap, pixel_shader=palette)
    group.append(bg_tile)

    # Header bar (Red if critical alert, Black if normal)
    header_color = 0xFF0000 if is_red_alert else 0x000000
    lbl_title = label.Label(terminalio.FONT, text=title, color=header_color, scale=2, x=10, y=18)
    lbl_coords = label.Label(terminalio.FONT, text=coords_text, color=0x000000, scale=2, x=10, y=54)
    status_color = 0xFF0000 if is_red_alert else 0x000000
    lbl_status = label.Label(terminalio.FONT, text=status_text, color=status_color, scale=2, x=10, y=94)

    group.append(lbl_title)
    group.append(lbl_coords)
    group.append(lbl_status)
    epd.root_group = group
    epd.refresh()
    print("e-Paper Display Refreshed (Persists with zero power!)")
# =================================================================
```

> [!note] Note on FeatherWing Button Pins & CircuitPython 11 API
> * **CircuitPython 11 Display Bus:** `FourWire` is imported from the top-level `fourwire` module (`import fourwire` $\rightarrow$ `fourwire.FourWire(...)`), as `displayio.FourWire` was removed in CircuitPython 10/11.
> * **FeatherWing Button Silkscreen:** Some revisions of the 2.9" e-Paper FeatherWing map Buttons A/B/C to `D5`, `D6`, `D9` or `D11`, `D12`, `D13`. Check the silkscreen labels on the back of your FeatherWing and adjust `board.D5` / `board.D6` / `board.D11` in the boilerplate if needed!

---

### Step 4: Create Data Structures for Rover Waypoints (`PC 4.2`)

Below the boilerplate in `code.py`, create a **Python list of dictionaries (`PC 4.2`)** to store each waypoint record read from `/waypoints.txt`, plus state variables tracking the selected waypoint and simulated rover fault status:

```python
# ================= STUDENT CODE SECTION ==========================
"""
Author: [Your Name]
Subject: Year 12 / Robotics & Mechatronics
Competency: ICTPRG302 - Stage 2 (CircuitPython 11)
Description: Field rover waypoint & tri-color e-Paper telemetry logger.
"""

# Data Structures: List of dictionaries storing mission waypoints (PC 4.2)
waypoints = []
current_index = 0
battery_low = False
```

#### Line-by-Line Breakdown
* `waypoints = []`: Creates an empty **Python `list` (`PC 4.2`)** that will hold one dictionary per valid line read from `/waypoints.txt`.
* `current_index = 0`: Tracks which waypoint in `waypoints` the operator is currently inspecting (`0`, `1`, or `2`).
* `battery_low = False`: Boolean (`True`/`False`) state flag toggled by the `FAULT` button to test our compound emergency logic.

> [!tip] Further Reading
> * [Python Docs: Data Structures (Lists & Dictionaries)](https://docs.python.org/3/tutorial/datastructures.html)

---

### Step 5: Code Sequential File Read & String Manipulation (`PC 4.3, 4.4, 5.1`)

Write `load_waypoints(filename)` to open `/waypoints.txt` sequentially using `with open(filename, "r")`, clean each line with `.strip()`, split fields on `","` using `.split(",")`, validate that all 3 fields exist and coordinates are valid digits, and append a dictionary to `waypoints`:

```python
# Sequential file read, validation, and string parsing (PC 4.3, 4.4)
def load_waypoints(filename):
    waypoints.clear()
    try:
        with open(filename, "r") as f:
            line_num = 0
            for raw_line in f:
                line_num += 1
                clean_line = raw_line.strip()  # String manipulation (PC 4.4)

                # Skip empty or commented lines
                if not clean_line or clean_line.startswith("#"):
                    continue

                parts = clean_line.split(",")  # Split CSV into list (PC 4.4)
                if len(parts) != 3:
                    print(f"WARN [Line {line_num}]: Malformed CSV skipped -> {clean_line}")
                    continue

                name = parts[0].strip().upper()
                x_str = parts[1].strip()
                y_str = parts[2].strip()

                if not name or not x_str.isdigit() or not y_str.isdigit():
                    print(f"WARN [Line {line_num}]: Invalid coordinates skipped -> {clean_line}")
                    continue

                # Store structured record in a dictionary (PC 4.2)
                record = {
                    "name": name,
                    "x": int(x_str),
                    "y": int(y_str)
                }
                waypoints.append(record)
        print(f"Loaded {len(waypoints)} valid waypoint(s) from {filename}.")
    except OSError as err:
        print(f"ERROR: Could not read {filename} -> {err}")
```

#### Line-by-Line Breakdown
* `with open(filename, "r") as f:`: Opens `/waypoints.txt` in **sequential read mode (`"r"`, `PC 4.3`)** and guarantees the file is closed automatically when the block ends.
* `clean_line = raw_line.strip()`: **String manipulation (`PC 4.4`)**—removes trailing `\r\n` newline characters and extra spaces.
* `parts = clean_line.split(",")`: **String splitting (`PC 4.4`)**—divides `"CRATER-RIM,145,88"` into `["CRATER-RIM", "145", "88"]`.
* `x_str.isdigit()`: Validates that the coordinate text contains only numeric digits before converting with `int(x_str)`, preventing `ValueError` crashes on corrupted lines.

> [!tip] Further Reading
> * [Adafruit CircuitPython Docs: Storage & File I/O (`CIRCUITPY`)](https://learn.adafruit.com/adafruit-feather-rp2040-rfm95/circuitpython-storage)
> * [Python Docs: String Methods (`.strip()`, `.split()`, `.isdigit()`)](https://docs.python.org/3/library/stdtypes.html#string-methods)

---

### Step 6: Code Sequential Mission Log Appending & Reader (`PC 4.3, 5.1`)

Write `append_mission_log()` to write telemetry entries sequentially to `/mission_log.txt` using `"a"` (append mode), and `print_mission_log()` so you can verify the log contents in the Serial Monitor:

```python
# Sequential file write (append mode) for mission history (PC 4.3)
def append_mission_log(wp_name, coords_str, status_msg):
    try:
        with open("/mission_log.txt", "a") as log_file:
            entry = f"{wp_name} | {coords_str} | {status_msg}\n"
            log_file.write(entry)
        print("LOGGED TO FLASH:", entry.strip())
    except OSError:
        print("NOTE: USB drive mounted read-only by host PC; set boot.py for flash write.")

# Sequential file read to inspect /mission_log.txt in Serial Monitor (PC 4.3, 5.1)
def print_mission_log():
    try:
        with open("/mission_log.txt", "r") as log_file:
            print("=== /mission_log.txt CONTENTS ===")
            for line in log_file:
                print(line.strip())
            print("=================================")
    except OSError:
        print("INFO: /mission_log.txt not created yet.")
```

> [!warning] Important CircuitPython Storage Rule (`boot.py`)
> By default in CircuitPython 11, your computer mounts `CIRCUITPY` as writable over USB, which makes the filesystem read-only to `code.py` (`OSError: [Errno 30] Read-only filesystem`). To allow `code.py` to write `/mission_log.txt`, your teacher will provide a 3-line `boot.py` file (`storage.remount("/", readonly=False)`) or show you how to toggle USB write mode during testing!

---

### Step 7: Implement Compound Safety Logic & Main Loop (`PC 3.2, 6.2`)

Complete the main control loop using **compound logical operators (`and`, `or`, `not`) (`PC 3.2`)**:
* **Critical Red Alert (`is_red_alert = True`):** Triggered if `battery_low` is `True` **AND** the rover is at a remote sector (`active["x"] > 100`), **OR** if `battery_low` is `True` and the waypoint is `"CRATER-RIM"`.
* **Publish Action (`"PUBLISH"`):** Transmits the telemetry packet via the **RFM95 LoRa radio**, refreshes the **2.9" Tri-Color e-Paper display** (highlighting critical alerts in **RED**), and appends the record to `/mission_log.txt`.

```python
# ================= MAIN EXECUTION LOOP ===========================
load_waypoints("/waypoints.txt")

if len(waypoints) == 0:
    update_tricolor_epaper("CONFIG ERROR", "No Valid Waypoints", "Check /waypoints.txt", True)
else:
    print("Rover Node Ready! Press D5 (NEXT), D6 (FAULT), or D11 (PUBLISH).")
    first = waypoints[0]
    print(f"Selected: {first['name']} ({first['x']}, {first['y']}) | Battery Low: {battery_low}")

while len(waypoints) > 0:
    cmd = read_buttons()

    if cmd == "NEXT":
        current_index = (current_index + 1) % len(waypoints)
        wp = waypoints[current_index]
        print(f"Selected [{current_index + 1}/{len(waypoints)}]: {wp['name']} ({wp['x']}, {wp['y']})")

    elif cmd == "FAULT":
        # Invert boolean flag using logical NOT (PC 3.2)
        battery_low = not battery_low
        print(f"Simulated Low-Battery Fault -> {battery_low}")

    elif cmd == "PUBLISH":
        active = waypoints[current_index]
        coords_text = f"Grid X:{active['x']} Y:{active['y']}"

        # Compound Logical Expressions (PC 3.2: and, or, not)
        remote_low_batt = (battery_low and active["x"] > 100)
        crater_hazard   = (battery_low and active["name"] == "CRATER-RIM")

        if remote_low_batt or crater_hazard:
            status_msg = "ALERT: RTB LOW BATT!"
            is_red = True
        elif battery_low and not remote_low_batt:
            status_msg = "WARN: LOCAL LOW BATT"
            is_red = False
        else:
            status_msg = "STATUS: NOMINAL OK"
            is_red = False

        # Output 1: Transmit over RFM95 LoRa Radio
        transmit_radio_telemetry(f"{active['name']},{active['x']},{active['y']},{status_msg}")

        # Output 2: Render Black/White/Red Tri-Color e-Paper Badge
        update_tricolor_epaper(active["name"], coords_text, status_msg, is_red)

        # Output 3: Append sequentially to /mission_log.txt
        append_mission_log(active["name"], coords_text, status_msg)
        print_mission_log()
```

#### Line-by-Line Breakdown
* `current_index = (current_index + 1) % len(waypoints)`: Uses the **modulo operator (`%`, `PC 2.2`)** to wrap circularly back to `0` at the end of the `waypoints` list.
* `battery_low = not battery_low`: Uses the **logical `not` operator (`PC 3.2`)** to toggle between `False` and `True`.
* `remote_low_batt = (battery_low and active["x"] > 100)`: Uses **logical `and` (`PC 3.2`)** so the high-priority red return-to-base alert triggers only when *both* the battery is low and the rover is more than `100` units away from base.
* `elif battery_low and not remote_low_batt:`: Combines `and` with `not` (`PC 3.2`) to display a non-red local warning when the rover has low battery close to base camp (`x <= 100`).

---

### Step 8: Test & Observe Tri-Color e-Paper Persistence

1. Save `code.py` on `CIRCUITPY`—CircuitPython 11 auto-reloads immediately.
2. Open the **Serial Monitor** in VS Code (`115200` baud) to watch live button feedback.
3. Press **Next** to select `CRATER-RIM (145, 88)`, press **Fault** (`battery_low = True`), and press **Publish**.
4. Watch the **2.9" Tri-Color e-Paper FeatherWing** perform a Black/White/Red refresh cycle and render `ALERT: RTB LOW BATT!` in **bright red**.
5. Unplug the USB-C cable completely—verify that the tri-color rover badge remains crisp on the e-Paper screen with zero power!

---

## Part 2: Technical Explanation

### 1. Tri-Color e-Paper (`SSD1680`) Display Architecture

Unlike backlit LCD/TFT screens that require continuous electrical power and refresh 60 times per second, the **Adafruit 2.9" Tri-Color eInk FeatherWing (`SSD1680`)** uses **bistable electrophoretic microcapsules** containing positively and negatively charged Black, White, and Red pigment particles:
* During `epd.refresh()` (~12–15 seconds for tri-color panels), voltage pulses move the black and red pigments to the surface to form your text and banners.
* Once the refresh finishes, the pigments stay physically locked in place even when battery or USB power is removed—making e-Paper ideal for field robotics tags, solar-powered sensor nodes, and asset badges.

### 2. Data Flow Across `CIRCUITPY` Flash, Radio & Display

```mermaid
flowchart LR
    A["/waypoints.txt<br/>(CIRCUITPY Flash)"] -- "open('r') + .split(',')" --> B["List of Dictionaries<br/>waypoints[]"]
    B -- "FeatherWing Buttons + Logic" --> C{"Compound Safety Check<br/>(and / or / not)"}
    C -- "SPI Bus (fourwire)" --> D["2.9&quot; Tri-Color e-Paper<br/>(Black / White / Red)"]
    C -- "SPI Bus (915 MHz)" --> E["RFM95 LoRa Packet TX"]
    C -- "open('a')" --> F["/mission_log.txt<br/>(CIRCUITPY Flash)"]
```