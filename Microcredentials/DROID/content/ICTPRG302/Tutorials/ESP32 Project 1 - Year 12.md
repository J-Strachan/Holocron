---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject:
  - 12 Networking
---

# Year 12 Stage 1: Reverse TFT Port & Range Visualiser

> [!info] Learning Objectives & Competency Focus
> Welcome to Year 12. In this 2-week Stage 1 project using **VS Code with PlatformIO**, you will master the built-in inputs and outputs of the **Adafruit ESP32-S3 Reverse TFT Feather**—its rear-facing **240×135 IPS TFT display** and three onboard tactile buttons (**`D0`**, **`D1`**, and **`D2`**)—by building an interactive **Network Port & Range Visualiser**. Mastering onboard button polling, state boundaries, and live TFT screen rendering here will give you the exact control interface you need in Stage 2 when you connect external output modules for your **LEGO City** build.
>
> **Assessed ICTPRG302 Criteria:** `2.1`, `2.2`, `2.3`, `2.4`, `2.5`, `3.1`, `4.1`

---

## Part 1: How-To Guide

### Prerequisites

* `Adafruit ESP32-S3 Reverse TFT Feather` (all-in-one board with built-in rear-facing 1.14" 240×135 color TFT and three onboard user buttons: `D0`, `D1`, and `D2`).
* USB-C data cable connected to your workstation (ensure your Linux account belongs to the `dialout` group).
* **Visual Studio Code** with the **PlatformIO IDE** extension installed.

---

### Step 1: Create Your Stage 1 PlatformIO Project in VS Code

1. Open **VS Code**, click the **PlatformIO Alien Head icon** in the left Activity Bar, and select **PIO Home** $\rightarrow$ **Open** $\rightarrow$ **+ New Project**.
2. Enter the following settings and click **Finish**:
   * **Name:** `Y12_Stage1_ReverseTFT`
   * **Board:** `Adafruit Feather ESP32-S3 Reverse TFT` (`adafruit_feather_esp32s3_reversetft`)
   * **Framework:** `Arduino`
3. Open `platformio.ini` in the Explorer sidebar and replace its contents with the configuration below so PlatformIO downloads the required Adafruit ST7789 display libraries:

```ini
[env:adafruit_feather_esp32s3_reversetft]
platform = espressif32
board = adafruit_feather_esp32s3_reversetft
framework = arduino
monitor_speed = 115200
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit ST7735 and ST7789 Library
```

4. Press `Ctrl + S` to save `platformio.ini` and wait for PlatformIO's bottom status bar to finish installing `lib_deps`.

---

### Step 2: Set Up the Provided Hardware Boilerplate in `src/main.cpp`

1. Open `src/main.cpp` and paste in the **Provided Hardware Boilerplate** below. On the **Adafruit ESP32-S3 Reverse TFT Feather**, the TFT screen uses dedicated built-in SPI pins (`TFT_CS`, `TFT_DC`, `TFT_RST`, `TFT_BACKLITE`, `TFT_I2C_POWER`) and three onboard buttons (`D0`, `D1`, `D2`).

```cpp
#include <Arduino.h>
#include <Adafruit_GFX.h>
#include <Adafruit_ST7789.h>

// ================= PROVIDED HARDWARE BOILERPLATE =================
// Built-in Reverse TFT Feather pins (defined automatically by board variant)
Adafruit_ST7789 tft = Adafruit_ST7789(TFT_CS, TFT_DC, TFT_RST);

// Polls the 3 onboard buttons on the ESP32-S3 Reverse TFT Feather:
// D0 (active LOW), D1 (active HIGH), D2 (active HIGH)
String readInput() {
  if (digitalRead(0) == LOW)  { delay(120); return "UP"; }    // Button D0
  if (digitalRead(1) == HIGH) { delay(120); return "DOWN"; }  // Button D1
  if (digitalRead(2) == HIGH) { delay(200); return "PRESET"; }// Button D2
  return "NONE";
}

// Renders 3 formatted telemetry lines onto the 240x135 Reverse TFT screen
void showOnScreen(String line1, String line2, String line3) {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(2);
  tft.setTextColor(ST77XX_CYAN);   tft.setCursor(8, 14); tft.println(line1);
  tft.setTextColor(ST77XX_WHITE);  tft.setCursor(8, 52); tft.println(line2);
  tft.setTextColor(ST77XX_GREEN);  tft.setCursor(8, 90); tft.println(line3);
}

void setup() {
  Serial.begin(115200);

  // Configure onboard Reverse TFT buttons (D0 has internal pull-up; D1 & D2 have pull-downs)
  pinMode(0, INPUT_PULLUP);
  pinMode(1, INPUT_PULLDOWN);
  pinMode(2, INPUT_PULLDOWN);

  // Power on the built-in TFT and backlight
  pinMode(TFT_I2C_POWER, OUTPUT);
  digitalWrite(TFT_I2C_POWER, HIGH);
  pinMode(TFT_BACKLITE, OUTPUT);
  digitalWrite(TFT_BACKLITE, HIGH);

  tft.init(135, 240);
  tft.setRotation(3);
  showOnScreen("PORT VISUALISER", "D0: +10  D1: -10", "D2: Jump Port 80");
}
// =================================================================
```

> [!example] Checkpoint 1
> Click the **PlatformIO: Build** checkmark icon (`✓`) in the bottom blue status bar to confirm the boilerplate compiles cleanly before writing your code.

---

### Step 3: Add Header Comments & Global Constants/Variables (`PC 2.1, 2.2, 2.3, 2.5`)

1. At the very top of `src/main.cpp` (above `#include <Arduino.h>`), add a structured documentation header (`PC 2.5`).
2. Below the boilerplate section, declare fixed port range constants (`MIN_PORT`, `MAX_PORT`, `STEP_SIZE`) and a global state variable `currentPort` (`PC 2.2, 2.3`):

```cpp
/*
 * Author: [Your Name]
 * Subject: Year 12 Networking (ACT BSSS)
 * Competency: ICTPRG302 - Stage 1
 * Hardware: Adafruit ESP32-S3 Reverse TFT Feather (Built-in TFT & Buttons)
 * Description: Handheld network port identifier and range visualiser.
 */

// ================= STUDENT CODE SECTION ==========================
// Global constants define fixed port boundaries (PC 2.3)
const int MIN_PORT  = 1;
const int MAX_PORT  = 500;
const int STEP_SIZE = 10;

// Global state variable remembers the selected port across loop() cycles
int currentPort = 20;
```

#### Line-by-Line Breakdown
* `/* ... */`: **Multi-line block comment (`PC 2.5`)**. Documents file authorship, course context, and purpose for code reviewers.
* `const int MIN_PORT = 1;` & `const int MAX_PORT = 500;`:
  * `const` (**Constant qualifier, `PC 2.3`**): Locks the boundary values in read-only memory so code cannot accidentally step outside the valid port range.
  * `int` (**Integer data type, `PC 2.2`**): Stores whole numbers.
* `int currentPort = 20;`: A mutable **global variable (`PC 2.3`)** initialised to `20`. Because it is declared outside `loop()`, its value persists between button presses.

> [!tip] Further Reading
> * [PlatformIO Docs: `platformio.ini` Project Configuration](https://docs.platformio.org/en/latest/projectconf/index.html)
> * [Adafruit ESP32-S3 Reverse TFT Feather Pinouts](https://learn.adafruit.com/esp32-s3-reverse-tft-feather/pinouts)
> * [Arduino Reference: `const` Qualifier & Variable Scope](https://docs.arduino.cc/language-reference/en/variables/variable-scope-qualifiers/const/)

---

### Step 4: Write the Network Service Classifier (`PC 2.1, 2.2, 3.1`)

Write a function named `getServiceLabel(int port)` that uses `if / else if / else` selection statements (`PC 3.1`) to identify common network protocols or port ranges:

```cpp
// Selection construct classifying port numbers into network services (PC 3.1)
String getServiceLabel(int port) {
  if (port == 20 || port == 21) {
    return "FTP (File Transfer)";
  } else if (port == 22) {
    return "SSH (Secure Shell)";
  } else if (port == 53) {
    return "DNS (Domain Name)";
  } else if (port == 80) {
    return "HTTP (Web Traffic)";
  } else if (port == 443) {
    return "HTTPS (Secure Web)";
  } else if (port < 100) {
    return "System Port (<100)";
  } else {
    return "Registered Port";
  }
}
```

#### Line-by-Line Breakdown
* `String getServiceLabel(int port)`: Declares a function returning a `String` that accepts a local integer parameter `port`.
* `if (port == 20 || port == 21)`: Tests exact equality (`==`, `PC 2.2`) for either FTP data (`20`) or control (`21`).
* `else if (port < 100)`: Evaluated only if none of the exact port numbers matched. Uses the **less-than relational operator (`<`, `PC 2.2`)** to group remaining low-numbered system ports.
* `else`: Fallback branch catching any port from `100` up to `MAX_PORT`.

> [!tip] Further Reading
> * [Arduino Reference: `if / else if / else` Control Structure](https://docs.arduino.cc/language-reference/en/structure/control-structure/if/)
> * [Arduino Reference: Comparison Operators (`==`, `<`, `>`)](https://docs.arduino.cc/language-reference/en/structure/comparison-operators/equalTo/)

---

### Step 5: Write the Visual Gauge Generator (`PC 2.3, 2.4, 3.1`)

Write `buildRangeGauge(int port)` using the built-in Arduino `map()` library function (`PC 2.4`) and a `for` iteration loop (`PC 3.1`) to render a 12-segment visual bar on the 240×135 TFT display:

```cpp
// Uses map() library function and a 'for' loop to draw a visual bar (PC 2.4, 3.1)
String buildRangeGauge(int port) {
  // Scale port (1..500) into 0..12 gauge blocks
  int filledBlocks = map(port, MIN_PORT, MAX_PORT, 0, 12);
  
  // Local variable scoped strictly inside this function (PC 2.3)
  String gauge = "[";
  for (int i = 0; i < 12; i++) {
    if (i < filledBlocks) {
      gauge += "=";
    } else {
      gauge += "-";
    }
  }
  gauge += "]";
  return gauge;
}
```

#### Line-by-Line Breakdown
* `int filledBlocks = map(port, MIN_PORT, MAX_PORT, 0, 12);`: Calls the external **`map()` library function (`PC 2.4`)** to scale `1–500` linearly into `0–12` character blocks.
* `String gauge = "[";`: Creates a **local variable (`PC 2.3`)** that exists only while `buildRangeGauge()` executes.
* `for (int i = 0; i < 12; i++)`: A fixed 12-pass **iteration loop (`PC 3.1`)**. Inside each iteration, a nested `if / else` appends `"="` for filled blocks and `"-"` for empty blocks, producing an indicator like `[===---------]`.

> [!tip] Further Reading
> * [Arduino Reference: `for` Iteration Loop](https://docs.arduino.cc/language-reference/en/structure/control-structure/for/)
> * [Arduino Reference: `map()` Math Library Function](https://docs.arduino.cc/language-reference/en/functions/math/map/)

---

### Step 6: Implement the Main Control Loop (`PC 3.1, 4.1`)

Complete `loop()` in `src/main.cpp` to read the onboard `D0`, `D1`, and `D2` buttons, enforce the `MIN_PORT` and `MAX_PORT` boundaries, and refresh the Reverse TFT display whenever a button is pressed:

```cpp
// Main input-process-output control loop (PC 4.1)
void loop() {
  String cmd = readInput();

  if (cmd == "UP" && (currentPort + STEP_SIZE) <= MAX_PORT) {
    currentPort += STEP_SIZE;
  } else if (cmd == "DOWN" && (currentPort - STEP_SIZE) >= MIN_PORT) {
    currentPort -= STEP_SIZE;
  } else if (cmd == "PRESET") {
    // Toggle between Port 80 (HTTP) and Port 443 (HTTPS)
    currentPort = (currentPort == 80) ? 443 : 80;
  }

  // Only redraw TFT when a valid button press occurred
  if (cmd != "NONE") {
    String serviceText = getServiceLabel(currentPort);
    String gaugeBar    = buildRangeGauge(currentPort);

    showOnScreen(
      "Port: " + String(currentPort),
      serviceText,
      gaugeBar
    );
  }
}
```

#### Line-by-Line Breakdown
* `if (cmd == "UP" && (currentPort + STEP_SIZE) <= MAX_PORT)`: Checks **both** that Button `D0` (`"UP"`) was pressed **and** (`&&`) that adding `10` will not exceed `500`.
* `currentPort += STEP_SIZE;`: **Compound addition operator (`PC 2.2`)**—adds `10` to `currentPort`.
* `currentPort = (currentPort == 80) ? 443 : 80;`: **Ternary operator** allowing Button `D2` (`"PRESET"`) to toggle quickly between HTTP (`80`) and HTTPS (`443`).
* `if (cmd != "NONE")`: Prevents continuous SPI screen redraws when no buttons are pressed, eliminating flicker on the Reverse TFT.

### Step 7: Build, Upload & Verify in PlatformIO

1. Connect the `Adafruit ESP32-S3 Reverse TFT Feather` via USB-C.
2. Click the **PlatformIO: Upload** arrow (`→`) in the bottom VS Code status bar.
3. Press **Button D0** (`+10`) and **Button D1** (`-10`) on the front edge of the board to step through port numbers, and press **Button D2** to toggle between Port `80` (`HTTP`) and Port `443` (`HTTPS`).

> [!example] Assessment Evidence Checkpoint (Stage 1)
> Commit and push `platformio.ini` and `src/main.cpp` to your Git repository, verifying that your header block and inline comments explain every function (`PC 2.5`).

---

## Part 2: Technical Explanation

### 1. ESP32-S3 Reverse TFT Feather Built-In I/O Architecture

The **Adafruit ESP32-S3 Reverse TFT Feather** integrates both user inputs and visual output onto a single microcontroller board with zero external wiring:
* **Onboard Input Buttons (`D0`, `D1`, `D2`):** Three tactile pushbuttons mounted on the front face of the board. `GPIO 0` (`D0`) uses an internal pull-up resistor (`INPUT_PULLUP`) and reads `LOW` when pressed (it also acts as the ROM bootloader button if held during reset), whereas `GPIO 1` (`D1`) and `GPIO 2` (`D2`) use internal pull-down resistors (`INPUT_PULLDOWN`) and read `HIGH` when pressed.
* **Rear-Facing 240×135 ST7789 IPS TFT Output:** Driven over a dedicated internal SPI bus (`TFT_CS`, `TFT_DC`, `TFT_RST`) with software-controlled power (`TFT_I2C_POWER`) and backlight (`TFT_BACKLITE`).

### 2. Why Guard Screen Redraws with `if (cmd != "NONE")`?

An ESP32-S3 runs `loop()` thousands of times per second. Calling `tft.fillScreen(ST77XX_BLACK)` on every pass would continuously clear and repaint all `240 × 135 = 32,400` pixels over SPI, causing noticeable screen flicker. Wrapping `showOnScreen()` inside `if (cmd != "NONE")` ensures the TFT output only updates when an onboard button input actually changes the program state.

### 3. Control Flow Architecture (`PC 3.1, 4.1`)

```mermaid
flowchart TD
    A["Start loop()"] --> B["Sequence: cmd = readInput()"]
    B --> C{"Selection: Which Onboard Button?"}
    C -- "D0 (UP) & <= 490" --> D["currentPort += 10"]
    C -- "D1 (DOWN) & >= 11" --> E["currentPort -= 10"]
    C -- "D2 (PRESET)" --> F["Toggle Port 80 / 443"]
    C -- "NONE" --> A
    D --> G["Call getServiceLabel(currentPort)"]
    E --> G
    F --> G
    G --> H["Iteration: 12-pass for loop builds gauge"]
    H --> I["Sequence: showOnScreen()"]
    I --> A
```