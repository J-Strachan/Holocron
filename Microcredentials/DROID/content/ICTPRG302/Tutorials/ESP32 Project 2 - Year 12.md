---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject:
  - 12 Networking
---
# Year 12 Stage 2: LEGO City Smart Traffic Light Controller

> [!info] Learning Objectives & Competency Focus
> 
> In this 2-week Stage 2 capstone project in **VS Code with PlatformIO**, you will combine the **Adafruit ESP32-S3 Reverse TFT Feather** (and its built-in 240×135 TFT display and `D0`/`D1`/`D2` buttons from Stage 1) with the **Jaycar XC3720 LED Traffic Light Module** and **provided LEGO bricks** to build an automated **LEGO City Smart Intersection & Emergency Traffic Controller**.
> 
> Your firmware will load intersection timing profiles sequentially from the ESP32-S3's internal flash storage (`LittleFS`—no SD card required), evaluate compound traffic & emergency override logic (`&&`, `||`, `!`), drive the physical Red/Yellow/Green LEDs, and log every phase change to flash.
> 
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `3.2`, `4.2`, `4.3`, `4.4`, `5.1`, `5.2`, `5.3`, `6.1`, `6.2`, `6.3`, `6.4`, `6.5`

## Part 1: How-To Guide

### Prerequisites & Hardware Wiring

1. `Adafruit ESP32-S3 Reverse TFT Feather` (with built-in 240×135 ST7789 display and `D0`/`D1`/`D2` buttons).
    
2. **Jaycar XC3720 LED Traffic Light Module (4-Pin Common-Cathode 3.3V/5V Module):**
    
    - The XC3720 module features three built-in current-limiting resistors and 4 male header pins labelled **`R`** (Red), **`Y`** (Yellow), **`G`** (Green), and **`GND`** (Ground).
        
    - Wire the XC3720 directly to the free GPIO pins on your Feather header using female-to-female Dupont jumper wires:
        
        - **`R` (Red LED):** `GPIO 12`
            
        - **`Y` (Yellow LED):** `GPIO 11`
            
        - **`G` (Green LED):** `GPIO 10`
            
        - **`GND` (Ground):** `GND`
            
3. **LEGO Assembly:** Build a physical LEGO City intersection mast and control kiosk using the provided LEGO Technic/System bricks so the **XC3720 Traffic Light Module** overlooks the roadway while the **ESP32-S3 Reverse TFT Feather** sits flush inside a roadside control box.
    

### Step 1: Clarify Specifications & Design Algorithm (`PC 1.1, 1.2, 6.1`)

Before coding:

1. Confirm your LEGO City intersection rules and XC3720 pinout (`GPIO 12` Red, `GPIO 11` Yellow, `GPIO 10` Green) with your teacher ("required personnel").
    
2. Complete your pre-code algorithm flowchart and test plan in `y12_ictprg302_stage2_verification_guide.md`.
    

### Step 2: Create the Stage 2 PlatformIO Project & `platformio.ini`

1. In **VS Code**, open **PIO Home** $\rightarrow$ **+ New Project**, name it `Y12_Stage2_LegoTraffic`, select **Board:** `Adafruit Feather ESP32-S3 Reverse TFT` (`adafruit_feather_esp32s3_reversetft`), and click **Finish**.
    
2. Replace `platformio.ini` with the configuration below. Because the XC3720 module uses standard digital `HIGH`/`LOW` GPIO outputs, no extra actuator libraries are needed beyond the ST7789 TFT display libraries and `LittleFS`:
    

```
[env:adafruit_feather_esp32s3_reversetft]
platform = espressif32
board = adafruit_feather_esp32s3_reversetft
framework = arduino
board_build.filesystem = littlefs
monitor_speed = 115200
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit ST7735 and ST7789 Library
```

3. Press `Ctrl + S` to save `platformio.ini` and wait for PlatformIO to finish configuring the environment.
    

### Step 3: Set Up the Provided Hardware & Traffic Light Boilerplate in `src/main.cpp`

Open `src/main.cpp` and paste in the **Provided Hardware & Traffic Light Boilerplate**. On first boot, this boilerplate seeds `/intersections.txt` in internal `LittleFS` flash with 3 LEGO City intersection profiles (`ZONE_NAME,GREEN_SEC,YELLOW_SEC`) and wraps the Reverse TFT (`240×135`), onboard buttons (`D0`, `D1`, `D2`), and XC3720 LEDs into a clean `setTrafficLights(redOn, yellowOn, greenOn)` helper function.

```
#include <Arduino.h>
#include <LittleFS.h>
#include <Adafruit_GFX.h>
#include <Adafruit_ST7789.h>

// ================= PROVIDED HARDWARE BOILERPLATE =================
// Jaycar XC3720 Traffic Light Module Pinout (Active HIGH)
#define RED_LED_PIN    12
#define YELLOW_LED_PIN 11
#define GREEN_LED_PIN  10

Adafruit_ST7789 tft = Adafruit_ST7789(TFT_CS, TFT_DC, TFT_RST);

// Reads the 3 onboard buttons on the ESP32-S3 Reverse TFT Feather:
// D0 = Cycle Intersection ("NEXT"), D1 = Toggle Emergency Vehicle ("EMERGENCY"), D2 = Step Light Phase ("STEP")
String readInput() {
  if (digitalRead(0) == LOW)  { delay(180); return "NEXT"; }
  if (digitalRead(1) == HIGH) { delay(200); return "EMERGENCY"; }
  if (digitalRead(2) == HIGH) { delay(220); return "STEP"; }
  return "NONE";
}

// Updates the built-in 240x135 Reverse TFT Kiosk display (3 lines)
void showKioskTFT(String line1, String line2, String line3) {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(2);
  tft.setTextColor(ST77XX_CYAN);   tft.setCursor(8, 14); tft.println(line1);
  tft.setTextColor(ST77XX_WHITE);  tft.setCursor(8, 52); tft.println(line2);
  tft.setTextColor(ST77XX_YELLOW); tft.setCursor(8, 90); tft.println(line3);
}

// Sets the physical Red, Yellow, and Green LEDs on the Jaycar XC3720 module
void setTrafficLights(bool redOn, bool yellowOn, bool greenOn) {
  digitalWrite(RED_LED_PIN,    redOn    ? HIGH : LOW);
  digitalWrite(YELLOW_LED_PIN, yellowOn ? HIGH : LOW);
  digitalWrite(GREEN_LED_PIN,  greenOn  ? HIGH : LOW);
}

void setupHardwareAndSeedFile() {
  Serial.begin(115200);
  if (!LittleFS.begin(true)) {
    Serial.println("CRITICAL: LittleFS mount failed!");
    return;
  }
  // Seed default LEGO City intersection timing profiles in internal flash if missing
  if (!LittleFS.exists("/intersections.txt")) {
    File f = LittleFS.open("/intersections.txt", FILE_WRITE);
    f.println("MAIN-ST,30,4");
    f.println("SCHOOL-ZN,15,3");
    f.println("HARBOUR-RD,45,5");
    f.close();
  }

  pinMode(RED_LED_PIN, OUTPUT);
  pinMode(YELLOW_LED_PIN, OUTPUT);
  pinMode(GREEN_LED_PIN, OUTPUT);
  setTrafficLights(true, false, false); // Default safe state: RED ON

  pinMode(0, INPUT_PULLUP);
  pinMode(1, INPUT_PULLDOWN);
  pinMode(2, INPUT_PULLDOWN);

  pinMode(TFT_I2C_POWER, OUTPUT);
  digitalWrite(TFT_I2C_POWER, HIGH);
  pinMode(TFT_BACKLITE, OUTPUT);
  digitalWrite(TFT_BACKLITE, HIGH);

  tft.init(135, 240);
  tft.setRotation(3);
}
// =================================================================
```

### Step 4: Declare Parallel Arrays for LEGO City Intersections (`PC 4.2`)

Below the boilerplate in `src/main.cpp`, declare parallel arrays (`PC 4.2`) to store up to 3 LEGO City intersection profiles read from `/intersections.txt`, along with state variables tracking each intersection's current light phase (`0 = RED`, `1 = GREEN`, `2 = YELLOW`) and whether an **Emergency Vehicle Override** is active:

```
// ================= STUDENT CODE SECTION ==========================
// Data Structures: Parallel arrays storing LEGO City intersection configs (PC 4.2)
const int MAX_ZONES = 3;
String zoneNames[MAX_ZONES];
int greenSeconds[MAX_ZONES];
int yellowSeconds[MAX_ZONES];

int currentPhase[MAX_ZONES]        = {0, 0, 0};          // 0=RED, 1=GREEN, 2=YELLOW
bool emergencyOverride[MAX_ZONES]  = {false, false, false};

int loadedZoneCount = 0;
int currentIndex = 0;
```

#### Line-by-Line Breakdown

- `const int MAX_ZONES = 3;`: Sets the fixed array capacity at compile time (`PC 2.3`).
    
- `String zoneNames[MAX_ZONES];`, `int greenSeconds[MAX_ZONES];`, `int yellowSeconds[MAX_ZONES];`:
    
    - **Parallel Arrays (`PC 4.2`)**: All arrays share the same zero-based index (`0` to `2`). For example, index `0` stores `"MAIN-ST"`, a `30`-second green phase, and a `4`-second yellow phase.
        
- `int currentPhase[MAX_ZONES] = {0, 0, 0};`: Tracks the active signal state per intersection (`0 = RED`, `1 = GREEN`, `2 = YELLOW`).
    
- `bool emergencyOverride[MAX_ZONES] = {false, false, false};`: Tracks whether an emergency vehicle siren/sensor is active at each intersection.
    

> [!tip] Further Reading
> 
> - [Arduino Reference: Arrays (`[]`)](https://docs.arduino.cc/language-reference/en/variables/data-types/array/ "null")
>     
> - [Arduino Reference: `bool` Data Type](https://docs.arduino.cc/language-reference/en/variables/data-types/bool/ "null")
>     

### Step 5: Code Sequential File Read & String Parsing (`PC 4.3, 4.4, 5.1`)

Write `loadZonesFromFile()` to read `/intersections.txt` sequentially from `LittleFS`, trim trailing whitespace, validate that both commas exist and timing values are positive integers, and populate your parallel arrays:

```
// Sequential file read, validation, and CSV string parsing (PC 4.3, 4.4)
void loadZonesFromFile() {
  File file = LittleFS.open("/intersections.txt", FILE_READ);
  if (!file) {
    Serial.println("ERROR: Could not open /intersections.txt");
    return;
  }

  loadedZoneCount = 0;
  int lineNum = 0;

  while (file.available() && loadedZoneCount < MAX_ZONES) {
    String line = file.readStringUntil('\n');
    lineNum++;
    line.trim(); // Remove trailing \r and spaces (PC 4.4)

    if (line.length() == 0 || line.startsWith("#")) {
      continue; // Skip blank or comment lines
    }

    // Locate the 2 comma delimiters in "ZONE_NAME,GREEN_SEC,YELLOW_SEC" (PC 4.4)
    int c1 = line.indexOf(',');
    int c2 = line.indexOf(',', c1 + 1);

    if (c1 <= 0 || c2 <= c1 + 1 || c2 >= line.length() - 1) {
      Serial.printf("WARN [Line %d]: Malformed zone CSV skipped -> '%s'\n", lineNum, line.c_str());
      continue;
    }

    String parsedName = line.substring(0, c1);
    int parsedGreen   = line.substring(c1 + 1, c2).toInt();
    int parsedYellow  = line.substring(c2 + 1).toInt();
    parsedName.trim();

    // Validate positive timing durations
    if (parsedName.length() == 0 || parsedGreen <= 0 || parsedYellow <= 0) {
      Serial.printf("WARN [Line %d]: Invalid name or timing skipped -> '%s'\n", lineNum, line.c_str());
      continue;
    }

    zoneNames[loadedZoneCount]     = parsedName;
    greenSeconds[loadedZoneCount]  = parsedGreen;
    yellowSeconds[loadedZoneCount] = parsedYellow;
    loadedZoneCount++;
  }
  file.close();
  Serial.printf("Loaded %d valid LEGO City intersection(s).\n", loadedZoneCount);
}
```

#### Line-by-Line Breakdown

- `File file = LittleFS.open("/intersections.txt", FILE_READ);`: Opens the configuration file in **sequential read mode (`PC 4.3`)**.
    
- `while (file.available() && loadedZoneCount < MAX_ZONES)`: Loops line by line until EOF or until the 3-element arrays are full.
    
- `int c1 = line.indexOf(',');` & `int c2 = line.indexOf(',', c1 + 1);`: Finds the index of both commas using **`indexOf()` (`PC 4.4`)**, starting the second search one character past `c1`.
    
- `line.substring(c1 + 1, c2).toInt()`: Extracts the substring between the commas and converts it from text into an integer (`toInt()`).
    

> [!tip] Further Reading
> 
> - [Espressif ESP32-S3 Docs: LittleFS Filesystem API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/filesystem.html "null")
>     
> - [Arduino Reference: `String.indexOf()` & `String.substring()`](https://docs.arduino.cc/language-reference/en/variables/data-types/stringObject/Functions/indexOf/ "null")
>     

### Step 6: Code Sequential Event Logging & Serial Log Reader (`PC 4.3, 5.1`)

Write `logTrafficEvent()` to append every signal phase change to `/traffic_log.txt` in `LittleFS`, and `printTrafficLog()` so you can inspect the log file by typing `'L'` in the PlatformIO Serial Monitor:

```
// Sequential file append recording LEGO traffic signal events (PC 4.3)
void logTrafficEvent(String zone, String lightState, int durationSec) {
  File logFile = LittleFS.open("/traffic_log.txt", FILE_APPEND);
  if (!logFile) {
    Serial.println("ERROR: Could not open /traffic_log.txt for append!");
    return;
  }
  String entry = zone + " | State=" + lightState + " | Duration=" + String(durationSec) + "s";
  logFile.println(entry);
  logFile.close();
  Serial.println("EVENT LOGGED: " + entry);
}

// Reads /traffic_log.txt sequentially to Serial Monitor for debugging/testing (PC 4.3, 5.1)
void printTrafficLog() {
  File logFile = LittleFS.open("/traffic_log.txt", FILE_READ);
  if (!logFile) {
    Serial.println("INFO: /traffic_log.txt does not exist yet.");
    return;
  }
  Serial.println("=== LEGO CITY /traffic_log.txt ===");
  while (logFile.available()) {
    Serial.println(logFile.readStringUntil('\n'));
  }
  Serial.println("==================================");
  logFile.close();
}
```

#### Line-by-Line Breakdown

- `LittleFS.open("/traffic_log.txt", FILE_APPEND)`: Opens `/traffic_log.txt` at the end of the file so new events append sequentially without overwriting prior history (`PC 4.3`).
    
- `Serial.println("EVENT LOGGED: " + entry);`: Provides immediate console feedback in PlatformIO's Serial Monitor (`115200` baud) during debugging (`PC 5.1`).
    

### Step 7: Implement Compound Safety Logic & Traffic Controller Loop (`PC 3.2, 6.2`)

Write a helper `applySignalOutput(int idx)` and complete `loop()` using **compound logical expressions (`&&`, `||`, `!`) (`PC 3.2`)**:

- **Button D0 (`"NEXT"`):** Switch between LEGO City intersections (`MAIN-ST` $\rightarrow$ `SCHOOL-ZN` $\rightarrow$ `HARBOUR-RD`).
    
- **Button D1 (`"EMERGENCY"`):** Toggle the **Emergency Vehicle Override** (`emergencyOverride[currentIndex]`).
    
- **Button D2 (`"STEP"`):** Advance the traffic light sequence (`RED` $\rightarrow$ `GREEN` $\rightarrow$ `YELLOW` $\rightarrow$ `RED`).
    
- **Compound Logic (`PC 3.2`):**
    
    - If `emergencyOverride[idx]` is active **AND** the intersection is `SCHOOL-ZN` (`idx == 1`), force **RED** (`setTrafficLights(true, false, false)`) to halt all cross-traffic immediately!
        
    - Else if `emergencyOverride[idx]` is active **OR** `currentPhase[idx] == 1`, activate **GREEN** (`setTrafficLights(false, false, true)`) to clear traffic ahead of the emergency vehicle!
        

```
// Evaluates compound boolean rules (PC 3.2) and drives the XC3720 Traffic Light LEDs
void applySignalOutput(int idx) {
  String stateLabel = "";
  int activeDuration = 0;

  // Compound Logical Interlock (PC 3.2):
  // 1. Emergency AND School Zone (idx == 1) -> Force ALL-RED halt!
  if (emergencyOverride[idx] && idx == 1) {
    setTrafficLights(true, false, false);
    stateLabel = "RED (SCHOOL HALT!)";
    activeDuration = 0;
  }
  // 2. Emergency (non-school) OR normal GREEN phase -> Activate GREEN LED
  else if (emergencyOverride[idx] || currentPhase[idx] == 1) {
    setTrafficLights(false, false, true);
    stateLabel = emergencyOverride[idx] ? "GREEN (EMERG CLR)" : "GREEN";
    activeDuration = greenSeconds[idx];
  }
  // 3. Normal YELLOW caution phase -> Activate YELLOW LED
  else if (currentPhase[idx] == 2) {
    setTrafficLights(false, true, false);
    stateLabel = "YELLOW";
    activeDuration = yellowSeconds[idx];
  }
  // 4. Default safe RED stop phase -> Activate RED LED
  else {
    setTrafficLights(true, false, false);
    stateLabel = "RED";
    activeDuration = greenSeconds[idx];
  }

  String modeText = emergencyOverride[idx] ? "EMERG: ACTIVE" : "Normal Cycle";
  showKioskTFT(
    "[" + String(idx + 1) + "] " + zoneNames[idx],
    "Light: " + stateLabel,
    modeText
  );
  logTrafficEvent(zoneNames[idx], stateLabel, activeDuration);
}

void setup() {
  setupHardwareAndSeedFile();
  loadZonesFromFile();

  if (loadedZoneCount > 0) {
    applySignalOutput(0);
  } else {
    showKioskTFT("CONFIG ERROR", "No valid zones!", "Check /intersections.txt");
  }
}

void loop() {
  // Type 'L' in PlatformIO Serial Monitor to inspect /traffic_log.txt (PC 5.1)
  if (Serial.available()) {
    char c = Serial.read();
    if (c == 'L' || c == 'l') {
      printTrafficLog();
    }
  }

  if (loadedZoneCount == 0) {
    return;
  }

  String cmd = readInput();

  if (cmd == "NEXT") {
    currentIndex = (currentIndex + 1) % loadedZoneCount;
    applySignalOutput(currentIndex);
  } else if (cmd == "EMERGENCY") {
    // Invert boolean emergency flag using logical NOT (!) (PC 3.2)
    emergencyOverride[currentIndex] = !emergencyOverride[currentIndex];
    applySignalOutput(currentIndex);
  } else if (cmd == "STEP") {
    // Cycle phase: 0 (RED) -> 1 (GREEN) -> 2 (YELLOW) -> 0 (RED)
    currentPhase[currentIndex] = (currentPhase[currentIndex] + 1) % 3;
    applySignalOutput(currentIndex);
  }
}
```

#### Line-by-Line Breakdown

- `if (emergencyOverride[idx] && idx == 1)`:
    
    - **Compound logical AND (`&&`, `PC 3.2`)**: Evaluates `true` **only** when Emergency Override is active **and** the selected zone is `SCHOOL-ZN` (`index 1`), forcing the XC3720 Red LED on (`setTrafficLights(true, false, false)`) to protect pedestrians.
        
- `else if (emergencyOverride[idx] || currentPhase[idx] == 1)`:
    
    - **Compound logical OR (`||`, `PC 3.2`)**: Turns on the XC3720 Green LED if _either_ an emergency vehicle override is active (on a non-school road) _or_ the intersection is in its normal green phase (`1`).
        
- `currentPhase[currentIndex] = (currentPhase[currentIndex] + 1) % 3;`: Uses the **modulo operator (`%`, `PC 2.2`)** to cycle cleanly through the 3 traffic light states (`0` $\rightarrow$ `1` $\rightarrow$ `2` $\rightarrow$ `0`).
    

### Step 8: Build, Upload & Test with Your LEGO City Intersection

1. Verify your **Jaycar XC3720 Traffic Light Module** jumper wires (`R` $\rightarrow$ `GPIO 12`, `Y` $\rightarrow$ `GPIO 11`, `G` $\rightarrow$ `GPIO 10`, `GND` $\rightarrow$ `GND`) and mount the module onto your LEGO City intersection mast.
    
2. Click **PlatformIO: Upload** (`→`) in VS Code, then open **PlatformIO: Serial Monitor** (`🔌`).
    
3. Press **Button D2** (`STEP`) to watch the physical Red, Yellow, and Green LEDs step through their sequence while the Reverse TFT kiosk updates.
    
4. Press **Button D0** (`NEXT`) to select `SCHOOL-ZN`, then press **Button D1** (`EMERGENCY`) to verify that the compound safety rule forces the Red LED on (`RED (SCHOOL HALT!)`).
    
5. Type `L` in the Serial Monitor and press **Enter** to inspect `/traffic_log.txt`.
    

> [!tip] Further Reading
> 
> - [Arduino Reference: Boolean Logical Operators (`&&`, `||`, `!`)](https://docs.arduino.cc/language-reference/en/structure/boolean-operators/logicalAnd/ "null")
>     
> - [Arduino Reference: `digitalWrite()`](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/ "null")
>     

## Part 2: Technical Explanation

### 1. Jaycar XC3720 LED Traffic Light Module Hardware Architecture

The **Jaycar XC3720** is a compact, 4-pin common-cathode LED module designed for microcontroller prototyping:

- **Integrated Current-Limiting Resistors:** Each of the three 5 mm LEDs (Red, Yellow, Green) has a built-in surface-mount resistor on the PCB, allowing `GPIO 12`, `GPIO 11`, and `GPIO 10` on the `Adafruit ESP32-S3 Reverse TFT Feather` to drive the `R`, `Y`, and `G` pins directly at `3.3 V` without external breadboard resistors.
    
- **Active-HIGH Logic:** Because all three LED cathodes share the common `GND` pin, setting a GPIO pin `HIGH` (`3.3 V`) illuminates that LED, while `LOW` (`0 V`) turns it off.
    

### 2. Traffic State Machine & Compound Safety Interlocks (`PC 3.2`)

```
flowchart LR
    A["/intersections.txt<br/>(LittleFS Flash)"] -- "FILE_READ + CSV Parse" --> B["Parallel Arrays<br/>zoneNames, Green/Yellow Secs"]
    B -- "D0/D1/D2 + Compound Logic" --> C{"Traffic & Emergency Rules<br/>(&& / || / !)"}
    C -- "GPIO 12 / 11 / 10" --> D["Jaycar XC3720 Module<br/>(Red / Yellow / Green LEDs)"]
    C -- "SPI Buffer Push" --> E["Reverse TFT Kiosk<br/>(240x135 Live Status)"]
    C -- "FILE_APPEND" --> F["/traffic_log.txt<br/>(LittleFS Flash)"]
```

In real-world intelligent transport systems (ITS), traffic controllers run a deterministic state machine (`RED` $\rightarrow$ `GREEN` $\rightarrow$ `YELLOW` $\rightarrow$ `RED`) paired with priority preemption overrides. Using compound boolean operators (`&&`, `||`, `!`) lets your firmware distinguish between a standard emergency green-wave (`emergencyOverride[idx] || currentPhase[idx] == 1`) and a mandatory school-zone pedestrian halt (`emergencyOverride[idx] && idx == 1`).

### 3. Onboard Flash Persistence (`LittleFS`) Without SD Cards (`PC 4.3`)

Using `board_build.filesystem = littlefs` in `platformio.ini` reserves a dedicated partition inside the ESP32-S3 Reverse TFT Feather's flash chip. Both `/intersections.txt` (timing configuration input) and `/traffic_log.txt` (sequential phase event history) persist across power cycles when the LEGO City intersection is unplugged between classes.