---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject: Robotics
---

# Stage 2: Field Rover Node & Tri-Color e-Paper Badge (CircuitPython 11)

> [!info] Learning Objectives & Competency Focus In Stage 2, you move from workstation Python onto real robotics hardware: the **Adafruit Feather RP2040 RFM95** stacked with the **Adafruit 2.9" Tri-Color eInk / ePaper Display FeatherWing (`SSD1680`)**.
> 
> Using **CircuitPython 11** and the **CircuitPython extension in VS Code**, you will build an autonomous **Field Rover Waypoint & Telemetry Badge**. Your firmware will sequentially read `/waypoints.txt` directly from the Feather's onboard `CIRCUITPY` flash drive (no SD card required!), parse comma-delimited coordinates, evaluate compound safety rules (`and`, `or`, `not`), drive the **Black / White / Red Tri-Color e-Paper Display** and **RFM95 LoRa packet radio**, and append mission logs to `/mission_log.txt`.
> 
> **Duration:** 2 Weeks
> 
> **Language:** CircuitPython 11.x
> 
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `3.2`, `4.2`, `4.3`, `4.4`, `5.1`, `5.2`, `5.3`, `6.1`, `6.2`, `6.3`, `6.4`, `6.5`

---
### Step 0: Clone the repository

Follow the instructions here to [[Clone]] your [[Repository]]:

[[Robotics Project 2 - Clone Repository]]

## Part 1: How-To Guide

### Prerequisites & Hardware Setup

1. **Hardware Stack:**
    
    - `Adafruit Feather RP2040 RFM95` stacked onto the `Adafruit 2.9" Tri-Color eInk / ePaper Display FeatherWing (SSD1680, 296×128 pixels)`.
    - USB-C data cable connected to your workstation (ensure your Linux account is in the `dialout` group so VS Code can open the serial REPL).
    - Confirm the **3 onboard tactile buttons** on the edge of the 2.9" e-Paper FeatherWing are accessible:
        - **Button A** (`board.D5` — Cycle Waypoint)
        - **Button B** (`board.D6` — Toggle Low-Battery / Hazard Fault)
        - **Button C** (`board.D11` — Transmit Radio Packet & Update e-Paper Badge)
2. **Workstation Software:**
    - **Visual Studio Code** installed on your workstation.

### Step 1: Install CircuitPython v11 (`.uf2`) on the Feather RP2040 RFM95

Before writing code, flash the **CircuitPython 11** runtime onto your microcontroller so it mounts as a `CIRCUITPY` USB drive:

1. **Download the Firmware:**
    
    - Open your web browser and go to [circuitpython.org/board/adafruit_feather_rp2040_rfm](https://circuitpython.org/board/adafruit_feather_rp2040_rfm/ "null").
        
    - Select **CircuitPython 11.x.x** (Latest Release) and download the `.uf2` file (e.g., `adafruit-circuitpython-adafruit_feather_rp2040_rfm-en_US-11.x.x.uf2`).
        
2. **Enter UF2 Bootloader Mode (`RPI-RP2`):**
    
    - Locate the two small buttons on the `Adafruit Feather RP2040 RFM95` labelled **BOOT** (or `BOOTSEL`) and **RST** (Reset).
        
    - **Press and hold** the **BOOT** button, tap and release the **RST** button once, and then release the **BOOT** button.
        
    - A removable USB drive named **`RPI-RP2`** will appear in your computer's file manager.
        
3. **Flash the `.uf2` File:**
    
    - Drag and drop (or copy via terminal) the downloaded `adafruit-circuitpython-...-11.x.x.uf2` file onto the **`RPI-RP2`** drive.
        
    - Once the copy finishes, the Feather will automatically reboot, `RPI-RP2` will disappear, and a new USB drive named **`CIRCUITPY`** will mount.
        

> [!example] Checkpoint 1 Open `CIRCUITPY/boot_out.txt` to verify the first line confirms `Adafruit CircuitPython 11.x.x on ...; Adafruit Feather RP2040 RFM with rp2040`.

### Step 2: Configure the CircuitPython Extension in VS Code

Using the **CircuitPython extension for VS Code** gives you autocomplete for `board` pins, one-click library installation into `CIRCUITPY/lib`, and a built-in Serial Monitor / REPL right inside VS Code.

1. **Install the Extension:**
    
    - Open **VS Code** and press `Ctrl + Shift + X` to open the **Extensions** sidebar.
        
    - Search for **`CircuitPython`** (published by **Joe DeVivo**, ID: `joedevivo.vscode-circuitpython`) and click **Install**.
        
2. **Open the `CIRCUITPY` Drive as Your Workspace:**
    
    - Click **File** $\rightarrow$ **Open Folder...**, select the mounted **`CIRCUITPY`** drive, and click **OK** (click _Yes, I trust the authors_ if prompted).
        
3. **Select Board & Serial Port in the VS Code Status Bar:**
    
    - Look at the bottom blue status bar in VS Code. The CircuitPython extension automatically detects your `CIRCUITPY` folder and adds board/serial controls:
        
        - Click **`Choose Board`** (or press `Ctrl + Shift + P` $\rightarrow$ `CircuitPython: Choose Board`) and select **`Adafruit Feather RP2040 RFM`**.
            
        - Click **`Select Serial Port`** (plug icon in the bottom status bar) and choose your Feather's serial port (e.g., `/dev/ttyACM0` on Ubuntu/Linux or `COMx` on Windows).
            
4. **Install Required CircuitPython 11 Libraries:**
    
    - Press `Ctrl + Shift + P`, type **`CircuitPython: Show Available Libraries`**, and install (or copy from your teacher's CircuitPython 11 bundle into `CIRCUITPY/lib/`) these three libraries:
        
        - `adafruit_ssd1680`
            
        - `adafruit_display_text`
            
        - `adafruit_rfm9x`
            
5. **Open the Built-In Serial Monitor / REPL:**
    
    - Click the **Open Serial Monitor** plug icon in the bottom VS Code status bar (or press `Ctrl + Shift + P` $\rightarrow$ `CircuitPython: Open Serial Monitor`) so you can see live `print()` output and error tracebacks whenever you save `code.py`.
        

### Step 3: Clarify Specifications & Design Algorithm (`PC 1.1, 1.2, 6.1`)

Before coding:

1. Confirm the required e-Paper badge layout (Black header banner, Waypoint Name, GPS/Grid Coordinates, and **RED** Critical Hazard Alert) with your teacher ("required personnel").
    
2. Complete your specification sign-off table and pre-code flowchart in `robotics_ictprg302_stage2_verification_guide.md`.
    

### Step 4: Create the Input Data File (`/waypoints.txt`) on `CIRCUITPY`

1. In the VS Code Explorer sidebar (showing your `CIRCUITPY` drive), click **New File** and name it `waypoints.txt` (`CIRCUITPY/waypoints.txt`).
    
2. Paste in the 3 comma-separated rover mission waypoints (`WAYPOINT_NAME,GRID_X,GRID_Y`):
    

```
BASE-CAMP,10,25
CRATER-RIM,145,88
SOLAR-ARRAY,210,12
```

3. Press `Ctrl + S` to save `waypoints.txt`.
    

### Step 5: Set Up the Provided Hardware Boilerplate in `code.py`

Open `CIRCUITPY/code.py` in VS Code and paste in the **Provided Hardware Boilerplate** below (compatible with **CircuitPython 11**, using `fourwire.FourWire` and `epd.root_group`). This boilerplate initialises the SPI bus, the **2.9" Tri-Color SSD1680 e-Paper display** (Black, White, and Red channels), the **RFM95 LoRa radio**, and the **3 onboard e-Paper FeatherWing buttons (`D5`, `D6`, `D11`)**, wrapping them into clean helper functions.

```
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
> 
> - **CircuitPython 11 Display Bus:** `FourWire` is imported from the top-level `fourwire` module (`import fourwire` $\rightarrow$ `fourwire.FourWire(...)`), as `displayio.FourWire` was removed in CircuitPython 10/11.
>     
> - **FeatherWing Button Silkscreen:** Some revisions of the 2.9" e-Paper FeatherWing map Buttons A/B/C to `D5`, `D6`, `D9` or `D11`, `D12`, `D13`. Check the silkscreen labels on the back of your FeatherWing and adjust `board.D5` / `board.D6` / `board.D11` in the boilerplate if needed!
>     

### Step 6: Create Data Structures for Rover Waypoints (`PC 4.2`)

Below the boilerplate in `code.py`, create a **Python list of dictionaries (`PC 4.2`)** to store each waypoint record read from `/waypoints.txt`, plus state variables tracking the selected waypoint and simulated rover fault status:

```
# ================= STUDENT CODE SECTION ==========================
"""
Author: [Your Name]
Subject: Robotics & Mechatronics
Competency: ICTPRG302 - Stage 2 (CircuitPython 11)
Description: Field rover waypoint & tri-color e-Paper telemetry logger.
"""

# Data Structures: List of dictionaries storing mission waypoints (PC 4.2)
waypoints = []
current_index = 0
battery_low = False
```

#### Line-by-Line Breakdown

- `waypoints = []`: Creates an empty **Python `list` (`PC 4.2`)** that will hold one dictionary per valid line read from `/waypoints.txt`.
    
- `current_index = 0`: Tracks which waypoint in `waypoints` the operator is currently inspecting (`0`, `1`, or `2`).
    
- `battery_low = False`: Boolean (`True`/`False`) state flag toggled by the `FAULT` button to test our compound emergency logic.
    

> [!tip] Further Reading
> 
> - [Python Docs: Data Structures (Lists & Dictionaries)](https://docs.python.org/3/tutorial/datastructures.html "null")
>     

### Step 7: Code Sequential File Read & String Manipulation (`PC 4.3, 4.4, 5.1`)

Write `load_waypoints(filename)` to open `/waypoints.txt` sequentially using `with open(filename, "r")`, clean each line with `.strip()`, split fields on `","` using `.split(",")`, validate that all 3 fields exist and coordinates are valid digits, and append a dictionary to `waypoints`:

```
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

- `with open(filename, "r") as f:`: Opens `/waypoints.txt` in **sequential read mode (`"r"`, `PC 4.3`)** and guarantees the file is closed automatically when the block ends.
    
- `clean_line = raw_line.strip()`: **String manipulation (`PC 4.4`)**—removes trailing `\r\n` newline characters and extra spaces.
    
- `parts = clean_line.split(",")`: **String splitting (`PC 4.4`)**—divides `"CRATER-RIM,145,88"` into `["CRATER-RIM", "145", "88"]`.
    
- `x_str.isdigit()`: Validates that the coordinate text contains only numeric digits before converting with `int(x_str)`, preventing `ValueError` crashes on corrupted lines.
    

> [!tip] Further Reading
> 
> - [Adafruit CircuitPython Docs: Storage & File I/O (`CIRCUITPY`)](https://learn.adafruit.com/adafruit-feather-rp2040-rfm95/circuitpython-storage "null")
>     
> - [Python Docs: String Methods (`.strip()`, `.split()`, `.isdigit()`)](https://docs.python.org/3/library/stdtypes.html#string-methods "null")
>     

### Step 8: Code Sequential Mission Log Appending & Reader (`PC 4.3, 5.1`)

Write `append_mission_log()` to write telemetry entries sequentially to `/mission_log.txt` using `"a"` (append mode), and `print_mission_log()` so you can verify the log contents in the VS Code CircuitPython Serial Monitor:

```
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

> [!warning] Important CircuitPython Storage Rule (`boot.py`) By default in CircuitPython 11, your computer mounts `CIRCUITPY` as writable over USB, which makes the filesystem read-only to `code.py` (`OSError: [Errno 30] Read-only filesystem`). To allow `code.py` to write `/mission_log.txt`, your teacher will provide a 3-line `boot.py` file (`storage.remount("/", readonly=False)`) or show you how to toggle USB write mode during testing!

### Step 9: Implement Compound Safety Logic & Main Loop (`PC 3.2, 6.2`)

Complete the main control loop using **compound logical operators (`and`, `or`, `not`) (`PC 3.2`)**:

- **Critical Red Alert (`is_red_alert = True`):** Triggered if `battery_low` is `True` **AND** the rover is at a remote sector (`active["x"] > 100`), **OR** if `battery_low` is `True` and the waypoint is `"CRATER-RIM"`.
    
- **Publish Action (`"PUBLISH"`):** Transmits the telemetry packet via the **RFM95 LoRa radio**, refreshes the **2.9" Tri-Color e-Paper display** (highlighting critical alerts in **RED**), and appends the record to `/mission_log.txt`.
    

```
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

- `current_index = (current_index + 1) % len(waypoints)`: Uses the **modulo operator (`%`, `PC 2.2`)** to wrap circularly back to `0` at the end of the `waypoints` list.
    
- `battery_low = not battery_low`: Uses the **logical `not` operator (`PC 3.2`)** to toggle between `False` and `True`.
    
- `remote_low_batt = (battery_low and active["x"] > 100)`: Uses **logical `and` (`PC 3.2`)** so the high-priority red return-to-base alert triggers only when _both_ the battery is low and the rover is more than `100` units away from base.
    
- `elif battery_low and not remote_low_batt:`: Combines `and` with `not` (`PC 3.2`) to display a non-red local warning when the rover has low battery close to base camp (`x <= 100`).
    

### Step 10: Test, Back Up to Git & Observe Tri-Color e-Paper Persistence

1. Press `Ctrl + S` in VS Code to save `code.py` on `CIRCUITPY`—CircuitPython 11 auto-reloads immediately and prints output in the VS Code CircuitPython Serial Monitor.
    
2. Press **Next** to select `CRATER-RIM (145, 88)`, press **Fault** (`battery_low = True`), and press **Publish**.
    
3. Watch the **2.9" Tri-Color e-Paper FeatherWing** perform a Black/White/Red refresh cycle and render `ALERT: RTB LOW BATT!` in **bright red**.
    
4. Unplug the USB-C cable completely—verify that the tri-color rover badge remains crisp on the e-Paper screen with zero power!
    
5. Copy your completed `code.py`, `waypoints.txt`, and verification guide into your course Git repository folder and push your commits (`git add`, `git commit`, `git push`).
    

## Part 2: Technical Explanation

### 1. How the VS Code CircuitPython Extension Works

Opening `CIRCUITPY` directly in VS Code with the **CircuitPython extension (`joedevivo.vscode-circuitpython`)** streamlines embedded Python development:

- **Board Type Stubs (`board` Autocomplete):** Selecting `Adafruit Feather RP2040 RFM` loads board-specific `.pyi` stub files so VS Code IntelliSense knows valid hardware pins (`board.RFM_CS`, `board.D9`, `board.SCK`) and flags typos before you even save.
    
- **Auto-Reload on Save:** Whenever you press `Ctrl + S` on `CIRCUITPY/code.py`, the CircuitPython 11 supervisor detects the file write over USB Mass Storage, soft-reboots the RP2040 VM, and streams `print()` output straight into the integrated VS Code Serial Monitor.
    
- **Library Bundle Management:** Running `CircuitPython: Show Available Libraries` pulls matching `.mpy` bytecode compiled specifically for your board's CircuitPython major version (`11.x`) directly into `CIRCUITPY/lib/`.
    

### 2. Tri-Color e-Paper (`SSD1680`) Display Architecture

Unlike backlit LCD/TFT screens that require continuous electrical power and refresh 60 times per second, the **Adafruit 2.9" Tri-Color eInk FeatherWing (`SSD1680`)** uses **bistable electrophoretic microcapsules** containing positively and negatively charged Black, White, and Red pigment particles:

- During `epd.refresh()` (~12–15 seconds for tri-color panels), voltage pulses move the black and red pigments to the surface to form your text and banners.
    
- Once the refresh finishes, the pigments stay physically locked in place even when battery or USB power is removed—making e-Paper ideal for field robotics tags, solar-powered sensor nodes, and asset badges.
    

### 3. Data Flow Across `CIRCUITPY` Flash, Radio & Display

```
flowchart LR
    A["/waypoints.txt<br/>(CIRCUITPY Flash)"] -- "open('r') + .split(',')" --> B["List of Dictionaries<br/>waypoints[]"]
    B -- "FeatherWing Buttons + Logic" --> C{"Compound Safety Check<br/>(and / or / not)"}
    C -- "SPI Bus (fourwire)" --> D["2.9&quot; Tri-Color e-Paper<br/>(Black / White / Red)"]
    C -- "SPI Bus (915 MHz)" --> E["RFM95 LoRa Packet TX"]
    C -- "open('a')" --> F["/mission_log.txt<br/>(CIRCUITPY Flash)"]
```