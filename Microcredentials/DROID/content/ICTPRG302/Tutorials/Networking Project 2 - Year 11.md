---
competency: ICTPRG302
isCurrent: true
needsUpdating: false
subject:
  - 11 Networking
---

# Stage 2: Network Status Badge & Flash Logger

> [!info] Learning Objectives & Competency Focus
> In this 2-week capstone project in **VS Code with PlatformIO**, you will build a dual-screen **Network Asset & Status Logger** without an SD card—using the ESP32's internal flash storage (`LittleFS`) to read target host lists, validate input records, append diagnostic logs, and publish persistent rack status badges to an e-Paper display.
>
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `3.2`, `4.2`, `4.3`, `4.4`, `5.1`, `5.2`, `5.3`, `6.1`, `6.2`, `6.3`, `6.4`, `6.5`

---

## Part 1: How-To Guide

### Prerequisites

* `Adafruit Feather ESP32` + `MiniTFT Joystick FeatherWing` + `Adafruit FeatherWing EPD` mounted on a FeatherWing Doubler/Tripler (with EPD `ECS` and `EDC` jumpered to `GPIO 15` and `GPIO 33`—check with your teacher).
* [[Networking Project 1 - Year 11]] completed.
* **Visual Studio Code** with the **PlatformIO IDE** extension installed.

---

### Step 0

1. Clone the project - [[Networking 11 Project 2 - Clone Repository]]

---

### Step 1: Clarify Specifications & Design Algorithm (`PC 1.1, 1.2, 6.1`)

Before writing code:
1. Confirm the required fields on the e-Paper badge with your teacher ("required personnel"): **Hostname**, **IP Address**, **Online/Offline State**, and **Critical Alert Banner**.
2. Complete your pre-code flowchart/pseudocode and test plan using the companion guide ([[Networking Project 2 Verification - Year 11]]).

---

### Step 2: Create the PlatformIO Project & `platformio.ini`

1. Open **VS Code**, click the File menu, then **Open Folder**.
2. Navigate to the folder that you cloned the Project1 repository into.
	1. Under Ubuntu, the project may be found under `~/Documents/Github/`
3. Open `platformio.ini` and update it to include `Adafruit EPD` and configure `LittleFS` as the default onboard flash filesystem:

```ini
[env:featheresp32]
platform = espressif32
board = featheresp32
framework = arduino
board_build.filesystem = littlefs
monitor_speed = 115200
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit ST7735 and ST7789 Library
    adafruit/Adafruit seesaw Library
    adafruit/Adafruit EPD
```

3. Save `platformio.ini` (`Ctrl + S`) so PlatformIO downloads `Adafruit EPD` and its dependencies.

---

### Step 3: Set Up the Starter Template in `src/main.cpp`

Open `src/main.cpp` and paste in the **Provided Hardware & Flash Boilerplate**. On first boot, this boilerplate automatically creates a 3-line `/hosts.txt` configuration file inside the ESP32's internal flash memory so no SD card is needed.

```cpp
#include <Arduino.h>
#include <LittleFS.h>
#include <Adafruit_GFX.h>
#include <Adafruit_ST7735.h>
#include <Adafruit_miniTFTWing.h>
#include "Adafruit_EPD.h"

// ================= PROVIDED HARDWARE BOILERPLATE =================
#define TFT_CS 14
#define TFT_DC 32
#define EPD_CS 15
#define EPD_DC 33

Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, -1);
Adafruit_miniTFTWing ss;
Adafruit_SSD1680 epd(250, 122, EPD_DC, -1, EPD_CS, -1, -1);

String readInput() {
  uint32_t btn = ss.readButtons();
  if (!(btn & TFTWING_BUTTON_UP))   { delay(150); return "UP"; }
  if (!(btn & TFTWING_BUTTON_DOWN)) { delay(150); return "DOWN"; }
  if (!(btn & TFTWING_BUTTON_A))    { delay(200); return "A"; }
  if (!(btn & TFTWING_BUTTON_B))    { delay(250); return "B"; }
  return "NONE";
}

void showTFT(String line1, String line2) {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextSize(1);
  tft.setTextColor(ST77XX_YELLOW); tft.setCursor(5, 15); tft.println(line1);
  tft.setTextColor(ST77XX_WHITE);  tft.setCursor(5, 42); tft.println(line2);
}

void showEPaper(String title, String ipLine, String statusLine, String alertLine) {
  epd.clearBuffer();
  epd.setTextColor(EPD_BLACK);
  epd.setTextSize(2); epd.setCursor(10, 10); epd.println(title);
  epd.setTextSize(1); epd.setCursor(10, 42); epd.println(ipLine);
  epd.setTextSize(2); epd.setCursor(10, 65); epd.println(statusLine);
  epd.setTextSize(1); epd.setCursor(10, 98); epd.println(alertLine);
  epd.display();
}

void setupHardwareAndSeedFile() {
  Serial.begin(115200);
  if (!LittleFS.begin(true)) {
    Serial.println("CRITICAL: LittleFS mount failed!");
    return;
  }
  if (!LittleFS.exists("/hosts.txt")) {
    File f = LittleFS.open("/hosts.txt", FILE_WRITE);
    f.println("GATEWAY,192.168.1.1");
    f.println("DNS-SRV,192.168.1.53");
    f.println("WEB-HOST,10.0.10.10");
    f.close();
  }
  ss.begin();
  ss.tftReset();
  ss.setBacklight(TFTWING_BACKLIGHT_ON);
  tft.initR(INITR_MINI160x80);
  tft.setRotation(3);
  epd.begin();
}
// =================================================================
```

---

### Step 4: Declare Parallel Arrays & Track Valid Count (`PC 4.2`)

Below the boilerplate in `src/main.cpp`, create parallel arrays to store up to 3 network hosts loaded from flash memory, plus `loadedHostCount` to safely handle files with fewer than 3 valid entries:

```cpp
// ================= STUDENT CODE SECTION ==========================
// Data Structures: Parallel arrays storing host records (PC 4.2)
const int MAX_HOSTS = 3;
String hostNames[MAX_HOSTS];
String hostIPs[MAX_HOSTS];
bool hostOnline[MAX_HOSTS] = {true, true, true};
int loadedHostCount = 0;
int currentIndex = 0;
```

#### Line-by-Line Breakdown
* `const int MAX_HOSTS = 3;`: Sets the fixed capacity of our arrays at compile time (`PC 2.3`).
* `String hostNames[MAX_HOSTS];` & `String hostIPs[MAX_HOSTS];`:
  * **1D Arrays (`PC 4.2`)**: The square brackets `[MAX_HOSTS]` reserve 3 contiguous slots in memory, indexed from `0` to `2` (`hostNames[0]`, `hostNames[1]`, `hostNames[2]`).
  * **Parallel Array Pattern**: Information for a single host is linked by sharing the same index across arrays—so `hostNames[0]` (`"GATEWAY"`) pairs with `hostIPs[0]` (`"192.168.1.1"`) and `hostOnline[0]` (`true`).
* `bool hostOnline[MAX_HOSTS] = {true, true, true};`: Initialises all 3 boolean (`true`/`false`) elements to `true` at startup.
* `int loadedHostCount = 0;`: Tracks how many valid lines were actually loaded from flash, preventing out-of-bounds access if `/hosts.txt` has fewer than 3 valid rows.

> [!tip] Further Reading
> * [Arduino Reference: Arrays (`[]`)](https://docs.arduino.cc/language-reference/en/variables/data-types/array/)
> * [Arduino Reference: `bool` Data Type](https://docs.arduino.cc/language-reference/en/variables/data-types/bool/)

---

### Step 5: Code Sequential File Read with Input Validation (`PC 4.3, 4.4, 5.1`)

Write `loadHostsFromFile()` to open `/hosts.txt` from `LittleFS`, read it line by line, strip trailing whitespace using `.trim()`, and validate each `"HOSTNAME,IP"` line before storing it.

> [!warning] Defensive Parsing & Validation
> Real configuration files often contain blank lines, missing commas, or malformed IP strings. Your code must check that:
> 1. A comma exists (`commaPos > 0`) and is not the last character (`commaPos < line.length() - 1`).
> 2. Both the parsed hostname and IP string are non-empty and the IP contains 3 dots (`'.'`).
> 3. Invalid lines are skipped with a Serial Monitor warning rather than crashing or loading blank records.

```cpp
// Helper: Validates basic IPv4 dotted-quad structure (PC 4.4, 5.2)
bool isValidIPFormat(String ip) {
  int dotCount = 0;
  for (int i = 0; i < ip.length(); i++) {
    if (ip.charAt(i) == '.') dotCount++;
  }
  return (ip.length() >= 7 && ip.length() <= 15 && dotCount == 3);
}

// Sequential file read, validation, and string manipulation (PC 4.3, 4.4)
void loadHostsFromFile() {
  File file = LittleFS.open("/hosts.txt", FILE_READ);
  if (!file) {
    Serial.println("ERROR: Could not open /hosts.txt");
    return;
  }

  loadedHostCount = 0;
  int lineNum = 0;

  while (file.available() && loadedHostCount < MAX_HOSTS) {
    String line = file.readStringUntil('\n');
    lineNum++;
    line.trim(); // Remove carriage return (\r) and extra spaces

    if (line.length() == 0 || line.startsWith("#")) {
      continue; // Safely skip empty or commented lines
    }

    int commaPos = line.indexOf(',');
    if (commaPos <= 0 || commaPos >= line.length() - 1) {
      Serial.printf("WARN [Line %d]: Malformed CSV record skipped -> '%s'\n", lineNum, line.c_str());
      continue;
    }

    String parsedName = line.substring(0, commaPos);
    String parsedIP   = line.substring(commaPos + 1);
    parsedName.trim();
    parsedIP.trim();

    if (parsedName.length() == 0 || !isValidIPFormat(parsedIP)) {
      Serial.printf("WARN [Line %d]: Invalid hostname or IP skipped -> '%s'\n", lineNum, line.c_str());
      continue;
    }

    hostNames[loadedHostCount] = parsedName;
    hostIPs[loadedHostCount]   = parsedIP;
    loadedHostCount++;
  }
  file.close();
  Serial.printf("Loaded %d valid host(s) from /hosts.txt\n", loadedHostCount);
}
```

#### Line-by-Line Breakdown
* `File file = LittleFS.open("/hosts.txt", FILE_READ);`: Opens `/hosts.txt` in **read-only mode (`PC 4.3`)** and returns a `File` handle object pointing to byte `0`.
* `if (!file)`: Evaluates `true` if the file failed to open (for example, if it was deleted), allowing the function to exit safely (`return;`).
* `while (file.available() && loadedHostCount < MAX_HOSTS)`:
  * **`while` loop (`PC 3.1, 4.3`)**: Continues reading sequentially as long as unread bytes remain in the file (`file.available()`) **and** our arrays still have free slots (`< MAX_HOSTS`).
* `String line = file.readStringUntil('\n');`: Reads characters sequentially from the file until it hits a newline (`\n`).
* `line.trim();`: **String manipulation (`PC 4.4`)**—strips invisible trailing `\r` (carriage return) and leading/trailing spaces that would otherwise corrupt string comparisons.
* `continue;`: Skips the remainder of the current `while` iteration and jumps immediately to reading the next line in the file.
* `int commaPos = line.indexOf(',');`: **String search (`PC 4.4`)**—returns the zero-based character index of the comma delimiter (or `-1` if no comma is found).
* `line.substring(0, commaPos)` & `line.substring(commaPos + 1)`:
  * **String slicing (`PC 4.4`)**: The first call extracts everything from index `0` up to (but not including) the comma (`HOSTNAME`); the second extracts everything from `commaPos + 1` to the end of the string (`IP`).
* `file.close();`: Closes the file handle and frees flash buffer memory.

> [!tip] Further Reading
> * [PlatformIO Docs: ESP32 Filesystem (`LittleFS`) Upload & Management](https://docs.platformio.org/en/latest/platforms/espressif32.html#uploading-files-to-file-system)
> * [Espressif ESP32 Arduino Docs: LittleFS Filesystem](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/filesystem.html)
> * [Arduino Reference: `String.indexOf()` & `String.substring()`](https://docs.arduino.cc/language-reference/en/variables/data-types/stringObject/Functions/indexOf/)

---

### Step 6: Code Sequential Log Appending & Serial Log Dump (`PC 4.3, 5.1`)

Write `saveLogEntry()` to append records to `/log.txt`, and `printLogHistory()` so you can inspect the entire sequential log file inside the **PlatformIO Serial Monitor** by sending `'L'` without needing an SD card reader:

```cpp
// Sequential file append for diagnostic history (PC 4.3)
void saveLogEntry(String host, String status) {
  File logFile = LittleFS.open("/log.txt", FILE_APPEND);
  if (!logFile) {
    Serial.println("ERROR: Failed to open /log.txt for appending!");
    return;
  }
  String record = host + " -> " + status;
  logFile.println(record);
  logFile.close();
  Serial.println("LOGGED: " + record);
}

// Sequential file read to verify /log.txt contents in Serial Monitor (PC 4.3, 5.1)
void printLogHistory() {
  File logFile = LittleFS.open("/log.txt", FILE_READ);
  if (!logFile) {
    Serial.println("INFO: No /log.txt file found yet.");
    return;
  }
  Serial.println("=== /log.txt CONTENTS ===");
  while (logFile.available()) {
    Serial.println(logFile.readStringUntil('\n'));
  }
  Serial.println("=========================");
  logFile.close();
}
```

#### Line-by-Line Breakdown
* `LittleFS.open("/log.txt", FILE_APPEND)`: Opens `/log.txt` in **append mode (`PC 4.3`)**. Unlike `FILE_WRITE` (which overwrites from byte `0`), `FILE_APPEND` positions the write pointer at the very end of the file so previous log lines are preserved (and creates the file automatically if it does not exist yet).
* `logFile.println(record);`: Writes the formatted text string followed by a newline (`\r\n`) into flash storage.
* `Serial.println("LOGGED: " + record);`: Prints real-time confirmation to the PlatformIO Serial Monitor (`115200` baud) for debugging and test verification (`PC 5.1, 5.3`).

> [!tip] Further Reading
> * [Arduino Reference: `while` Loop](https://docs.arduino.cc/language-reference/en/structure/control-structure/while/)
> * [Arduino Reference: `Serial.println()`](https://docs.arduino.cc/language-reference/en/functions/communication/serial/println/)

---

### Step 7: Implement Compound Logic & Safe Main Control Loop (`PC 3.2, 6.2`)

Guard `setup()` and `loop()` against empty host arrays (`loadedHostCount == 0`) so the program handles corrupted input files gracefully, and allow typing `'L'` in the PlatformIO Serial Monitor to dump `/log.txt`:

```cpp
void setup() {
  setupHardwareAndSeedFile();
  loadHostsFromFile();

  if (loadedHostCount > 0) {
    showTFT(hostNames[0] + " (" + hostIPs[0] + ")", "State: ONLINE");
  } else {
    showTFT("CONFIG ERROR", "No valid hosts!");
  }
}

void loop() {
  // Check PlatformIO Serial Monitor for 'L' command to inspect /log.txt (PC 5.1)
  if (Serial.available()) {
    char cmd = Serial.read();
    if (cmd == 'L' || cmd == 'l') {
      printLogHistory();
    }
  }

  // Prevent division-by-zero if /hosts.txt had 0 valid entries
  if (loadedHostCount == 0) {
    return;
  }

  String action = readInput();

  if (action == "DOWN") {
    currentIndex = (currentIndex + 1) % loadedHostCount;
  } else if (action == "UP") {
    currentIndex = (currentIndex - 1 + loadedHostCount) % loadedHostCount;
  } else if (action == "A") {
    // Invert boolean state (ONLINE <-> OFFLINE)
    hostOnline[currentIndex] = !hostOnline[currentIndex];
  } else if (action == "B") {
    String statusText = hostOnline[currentIndex] ? "ONLINE" : "OFFLINE";
    String alertMsg = "Status Normal";

    // Compound logical expressions (PC 3.2)
    if (!hostOnline[currentIndex] && currentIndex == 0) {
      alertMsg = "CRITICAL: GATEWAY DOWN!";
    } else if (!hostOnline[currentIndex] || currentIndex == 1) {
      alertMsg = "WARNING: CHECK DNS/NODE";
    }

    showEPaper(hostNames[currentIndex], "IP: " + hostIPs[currentIndex], statusText, alertMsg);
    saveLogEntry(hostNames[currentIndex], statusText);
  }

  if (action == "UP" || action == "DOWN" || action == "A") {
    String st = hostOnline[currentIndex] ? "ONLINE" : "OFFLINE";
    showTFT(hostNames[currentIndex] + " (" + hostIPs[currentIndex] + ")", "State: " + st);
  }
}
```

#### Line-by-Line Breakdown
* `if (cmd == 'L' || cmd == 'l')`: Uses the **logical OR operator (`||`, `PC 3.2`)** so either uppercase `'L'` or lowercase `'l'` triggers `printLogHistory()`.
* `currentIndex = (currentIndex + 1) % loadedHostCount;`: Uses the **modulo (remainder) operator (`%`, `PC 2.2`)** to wrap circularly back to index `0` once `currentIndex` reaches the end of the array (`2 + 1 = 3`, and `3 % 3 = 0`).
* `hostOnline[currentIndex] = !hostOnline[currentIndex];`: Uses the **logical NOT operator (`!`, `PC 3.2`)** to flip `true` to `false` or `false` to `true`.
* `String statusText = hostOnline[currentIndex] ? "ONLINE" : "OFFLINE";`: **Ternary conditional operator**—a compact one-line `if/else` expression that chooses `"ONLINE"` when `true` and `"OFFLINE"` when `false`.
* `if (!hostOnline[currentIndex] && currentIndex == 0)`:
  * **Compound logical expression (`PC 3.2`)**: Combines logical NOT (`!`), logical AND (`&&`), and equality (`==`). Evaluates to `true` **only** when the selected host is offline **and** it is index `0` (`GATEWAY`).
* `else if (!hostOnline[currentIndex] || currentIndex == 1)`: Uses **logical OR (`||`)** to trigger a warning if *either* any non-gateway host is offline *or* the user is inspecting the DNS server (`index 1`).

---

### Step 8: Upload & Open the PlatformIO Serial Monitor

1. Click the **PlatformIO: Upload** arrow (`→`) in the VS Code status bar to flash `src/main.cpp` to the ESP32.
2. Click the **PlatformIO: Serial Monitor** plug icon (`🔌`) in the VS Code status bar (it automatically opens at `115200` baud because of `monitor_speed = 115200` in `platformio.ini`).
3. Click inside the VS Code terminal pane, type `L`, and press **Enter** to inspect `/log.txt` directly from flash storage.

> [!tip] Further Reading
> * [PlatformIO Docs: VS Code Serial Monitor](https://docs.platformio.org/en/latest/integration/ide/vscode.html#serial-monitor)
> * [Arduino Reference: Boolean / Logical Operators (`&&`, `||`, `!`)](https://docs.arduino.cc/language-reference/en/structure/boolean-operators/logicalAnd/)
> * [Arduino Reference: Remainder / Modulo Operator (`%`)](https://docs.arduino.cc/language-reference/en/structure/arithmetic-operators/remainder/)

---

## Part 2: Technical Explanation

### 1. Internal Flash Filesystem (`LittleFS`) vs. SD Cards (`PC 4.3`)

The `Adafruit Feather ESP32` contains **4 MB of onboard SPI flash memory**. Setting `board_build.filesystem = littlefs` in `platformio.ini` configures the ESP32 flash partition table to mount a lightweight, wear-levelled filesystem called **LittleFS**.

```mermaid
flowchart LR
    A["/hosts.txt in Flash<br/>(GATEWAY,192.168.1.1)"] -- "FILE_READ + Validation<br/>loadHostsFromFile()" --> B["SRAM Parallel Arrays<br/>hostNames[] & hostIPs[]"]
    B -- "Joystick + Buttons" --> C["Compound Logic Check<br/>(!online && index == 0)"]
    C -- "FILE_APPEND<br/>saveLogEntry()" --> D["/log.txt in Flash"]
    C -- "SPI Buffer Push<br/>showEPaper()" --> E["e-Paper Display<br/>(Zero-Power Persistence)"]
```

* **`FILE_READ`:** Opens an existing file at byte `0` and reads sequentially using `readStringUntil('\n')`.
* **`FILE_APPEND`:** Opens `/log.txt` and moves the write pointer to the end of the file so new diagnostic events are added without erasing historical entries.

### 2. Defensive Input Validation & String Parsing (`PC 4.4`)

Text files stored in flash can be edited or corrupted. Without validation, calling `line.substring(0, commaPos)` when `commaPos == -1` (missing comma) or executing `currentIndex % loadedHostCount` when `loadedHostCount == 0` causes undefined behavior or a fatal ESP32 Guru Meditation division-by-zero panic. Validating delimiter positions and IPv4 dot counts before incrementing `loadedHostCount` ensures bad lines are safely rejected.

### 3. Compound Boolean Logic (`PC 3.2`)

Real-world network alerts rarely depend on a single condition. Combining relational operators (`==`) with logical operators (`&&` AND, `||` OR, `!` NOT) lets your program prioritise alerts:
* `!hostOnline[currentIndex] && currentIndex == 0` evaluates to `true` **only** when both conditions hold (the node is offline **and** it is index `0`, the primary gateway).

### 4. Dual-Display Architecture: TFT vs. e-Paper (`EPD`)

* **MiniTFT (`ST7735`):** Backlit active LCD/TFT screen with fast refresh rates (~50 ms)—ideal for real-time menu scrolling and button feedback.
* **FeatherWing EPD (`SSD1680`):** Bistable electrophoretic ink display. Microscopic black and white charged capsules physically move into position during a ~2-second refresh and remain locked in place when power is completely disconnected—making it ideal for persistent server-rack status tags.