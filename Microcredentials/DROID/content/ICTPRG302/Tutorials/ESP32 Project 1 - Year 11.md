---
competency: ICTPRG302
isCurrent: true
needsUpdating: false
subject:
  - 11 Networking
---

# Stage 1: Interactive Port & Signal Bar Tool

> [!info] Learning Objectives & Competency Focus
> In this 2-week project, you will build a handheld **Network Port & Range Tool** using an `Adafruit Feather ESP32` and a `Mini Color TFT with Joystick FeatherWing` inside **VS Code with PlatformIO**.
>
> **Assessed ICTPRG302 Criteria:** `2.1`, `2.2`, `2.3`, `2.4`, `2.5`, `3.1`, `4.1`

---

## Part 1: How-To Guide

### Prerequisites

* `Adafruit Feather ESP32` stacked onto the `Mini Color TFT with Joystick FeatherWing`.
* Micro-USB data cable connected to your workstation (ensure your user is in the `dialout` group on Linux).
* **Visual Studio Code** with the **PlatformIO IDE** extension installed.

---
### Step 0: Installing PlatformIO Extension

1. **Open the Extensions view** Click the Extensions icon in the left sidebar, which looks like stacked squares, or press Ctrl+Shift+X on Windows and Linux, or Command+Shift+X on macOS.
2. **Search for the extension** Type “PlatformIO” into the search bar.
3. **Install the extension** Locate the official “PlatformIO IDE” extension and click the Install button.
4. **Wait for the download** The installation process automatically downloads Python, PlatformIO Core, and the build tools. *This can take 5 to 15 minutes* depending on your internet connection, so do not close Visual Studio Code while it is working.
5. **Reload Visual Studio Code** Once the installation finishes, a prompt will appear asking you to reload. Click Reload Now to restart the program.
6. **Verify the installation** After reloading, a new PlatformIO icon—which looks like an alien head—will appear in the left sidebar. Click this icon to open the PlatformIO Home page and confirm the installation was successful.

---

### Step 1: Open Cloned Project

1. Open **VS Code**, click the File menu, then **Open Folder**.
2. Navigate to the folder that you cloned the Project1 repository into.
	1. Under Ubuntu, the project may be found under `~/Documents/Github/`
3. Once the project workspace opens, open `platformio.ini` in the Explorer sidebar and replace its contents with the configuration below so PlatformIO automatically downloads the required Adafruit libraries and sets the Serial Monitor speed:

```ini
[env:featheresp32]
platform = espressif32
board = featheresp32
framework = arduino
monitor_speed = 115200
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit ST7735 and ST7789 Library
    adafruit/Adafruit seesaw Library
```

4. Press `Ctrl + S` to save `platformio.ini` and wait for PlatformIO's bottom status bar to finish installing `lib_deps`.

> [!note] This may take some time the first time this is performed.

---

### Step 2: Set Up the Starter Template in `src/main.cpp`

1. In the VS Code Explorer, open `src/main.cpp` and replace its default contents with the **Provided Hardware Boilerplate** below. Notice that PlatformIO standard C++ files require `#include <Arduino.h>` at the top.

```cpp
#include <Arduino.h>
#include <Adafruit_GFX.h>
#include <Adafruit_ST7735.h>
#include <Adafruit_miniTFTWing.h>

// ================= PROVIDED HARDWARE BOILERPLATE =================
#define TFT_CS 14
#define TFT_DC 32
Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, -1);
Adafruit_miniTFTWing ss;

// Reads the joystick/buttons and returns a simple text command
String readInput() {
  uint32_t btn = ss.readButtons();
  if (!(btn & TFTWING_BUTTON_UP))   { delay(150); return "UP"; }
  if (!(btn & TFTWING_BUTTON_DOWN)) { delay(150); return "DOWN"; }
  if (!(btn & TFTWING_BUTTON_A))    { delay(200); return "A"; }
  return "NONE";
}

// Displays 3 large-font lines cleanly on the 160x80 MiniTFT screen (max 13 chars/line)
void showOnScreen(String line1, String line2, String line3) {
  tft.fillScreen(ST77XX_BLACK);
  tft.setTextWrap(false);
  tft.setTextSize(2);
  tft.setTextColor(ST77XX_CYAN);   tft.setCursor(4, 6);  tft.println(line1);
  tft.setTextColor(ST77XX_WHITE);  tft.setCursor(4, 32); tft.println(line2);
  tft.setTextColor(ST77XX_GREEN);  tft.setCursor(4, 58); tft.println(line3);
}

void setup() {
  Serial.begin(115200);
  if (!ss.begin()) {
    Serial.println("seesaw couldn't be found!");
    while (1) delay(10);
  }
  ss.tftReset();
  ss.setBacklight(TFTWING_BACKLIGHT_ON);
  tft.initR(INITR_MINI160x80);
  tft.setRotation(3);
  showOnScreen("PORT TOOL", "UP/DN: Port", "A: Port 80");
}

// Empty loop() placeholder so the starter code compiles (you will complete this in Step 6)
void loop() {
}
// =================================================================

```

> [!example] Checkpoint 1
> Click the **PlatformIO: Build** checkmark icon (`✓`) in the blue bottom status bar of VS Code to verify your project compiles cleanly before adding your own functions.

---

### Step 3: Add Header Comments & Global Variables (`PC 2.1, 2.2, 2.3, 2.5`)

1. At the very top of `src/main.cpp` (above `#include <Arduino.h>`), add a structured block comment documenting your name, competency unit, and program purpose (`PC 2.5`).
2. Below the boilerplate section, declare your global constants and state variable (`PC 2.2, 2.3`):

```cpp
/*
 * Author: [Your Name]
 * Competency: ICTPRG302 - Stage 1
 * Description: Handheld TCP/UDP port reference and range visualiser.
 */

// ================= STUDENT CODE SECTION ==========================
// Global constants define fixed boundaries (PC 2.3)
const int MIN_PORT = 1;
const int MAX_PORT = 500;

// Global state variable tracks the currently selected port
int currentPort = 22;
```

#### Line-by-Line Breakdown
* `/* ... */`: **Multi-line block comment (`PC 2.5`)**. Everything between `/*` and `*/` is ignored by the compiler and serves as documentation for other developers.
* `// ...`: **Single-line comment (`PC 2.5`)**. Everything after `//` on that line is ignored by the compiler.
* `const int MIN_PORT = 1;`:
  * `const` (**Constant qualifier, `PC 2.3`**): Locks the value in memory so it cannot be accidentally modified while the program runs.
  * `int` (**Data type, `PC 2.2`**): Specifies a whole number (integer).
  * `MIN_PORT` (**Identifier, `PC 2.1`**): Written in `UPPER_SNAKE_CASE` by convention for constants.
  * `= 1;` (**Assignment operator & statement terminator, `PC 2.1, 2.2`**): Stores `1` into `MIN_PORT` and ends the C++ statement with a semicolon (`;`).
* `int currentPort = 22;`: Declares a mutable **global variable** (`PC 2.3`) outside all functions so its value is remembered across every cycle of `loop()`.

> [!tip] Further Reading
> * [PlatformIO Docs: `platformio.ini` Project Configuration](https://docs.platformio.org/en/latest/projectconf/index.html)
> * [Arduino Reference: Comments (`//` and `/* */`)](https://docs.arduino.cc/language-reference/en/structure/further-syntax/comments/)
> * [Arduino Reference: `const` Qualifier & Variable Scope](https://docs.arduino.cc/language-reference/en/variables/variable-scope-qualifiers/const/)

---

### Step 4: Write the Port Classification Function (`PC 2.1, 2.2, 3.1`)

**Above `setup()`** Write a function named `getServiceName(int port)` that uses `if / else if / else` selection statements to return the service protocol name for common ports (`21`, `22`, `53`, `80`, `443`).

```cpp
// Selection construct mapping port numbers to network services (PC 3.1)
String getServiceName(int port) {
  if (port == 21) {
    return "FTP (File Transfer)";
  } else if (port == 22) {
    return "SSH (Secure Shell)";
  } else if (port == 53) {
    return "DNS (Domain Name)";
  } else if (port == 80) {
    return "HTTP (Web)";
  } else if (port == 443) {
    return "HTTPS (Secure Web)";
  } else {
    return "Custom / Other";
  }
}
```

#### Line-by-Line Breakdown
* `String getServiceName(int port)`:
  * `String`: The **return data type**—promises the function will send back a text string when finished.
  * `getServiceName`: The function name (`camelCase`).
  * `(int port)`: The **parameter list**—accepts a local integer copy of whichever port number is passed into the function.
* `if (port == 21) {`:
  * `if`: Starts a conditional **selection construct (`PC 3.1`)**.
  * `(port == 21)`: Boolean comparison expression (`PC 2.2`). Note the **double equals (`==`)** used to *compare* two values, whereas a single equals (`=`) *assigns* a value.
  * `{`: Opens the code block that runs only if the condition evaluates to `true`.
* `return "FTP (File Transfer)";`: Immediately exits the function and hands that `String` back to the caller.
* `} else if (port == 22) {`: Closes the previous block (`}`) and tests an alternative condition **only if** all earlier conditions were `false`.
* `} else {`: The fallback ("catch-all") branch that executes when none of the specific port numbers match.

> [!tip] Further Reading
> * [Arduino Reference: `if` Statement](https://docs.arduino.cc/language-reference/en/structure/control-structure/if/)
> * [Arduino Reference: `else` / `else if` Clause](https://docs.arduino.cc/language-reference/en/structure/control-structure/else/)
> * [Arduino Reference: Comparison Operators (`==`, `!=`, `<`, `>`)](https://docs.arduino.cc/language-reference/en/structure/comparison-operators/equalTo/)

---

### Step 5: Write the Visual Bar Generator (`PC 2.3, 2.4, 3.1`)

Write a function named `buildLevelBar(int port)` that uses the built-in Arduino `map()` library function and a `for` iteration loop to construct a visual string of `#` characters (between 1 and 10 blocks).

```cpp
// Iteration construct and library function usage (PC 2.4, 3.1)
String buildLevelBar(int port) {
  // Scale port (1..500) into a block count (1..10)
  int blocks = map(port, MIN_PORT, MAX_PORT, 1, 10);
  
  // Local variable scoped only to this function (PC 2.3)
  String bar = "[";
  for (int i = 0; i < 10; i++) {
    if (i < blocks) {
      bar += "#";
    } else {
      bar += "-";
    }
  }
  bar += "]";
  return bar;
}

```

#### Line-by-Line Breakdown
* `int blocks = map(port, MIN_PORT, MAX_PORT, 1, 10);`:
  * Calls the built-in Arduino math library function **`map()` (`PC 2.4`)**.
  * Takes `port` (which sits in the input range `MIN_PORT` to `MAX_PORT`, i.e., `1–500`) and proportionally scales it into the target range `1` to `10`.
* `String bar = "";`: Creates an empty **local variable (`PC 2.3`)** that exists only inside `buildLevelBar()`.
* `for (int i = 0; i < blocks; i++) {`: Starts a counted **iteration loop (`PC 3.1`)** controlled by three semicolon-separated expressions:
  1. **Initialisation (`int i = 0`):** Creates loop counter `i` starting at `0` (runs once before the loop begins).
  2. **Condition (`i < blocks`):** Checked before every pass; the loop keeps repeating as long as `i` is strictly less than `blocks`.
  3. **Increment (`i++`):** Shorthand for `i = i + 1`; adds `1` to `i` at the end of each pass.
* `bar += "#";`: **Compound concatenation operator (`PC 2.2`)**—appends one `#` character onto the end of `bar` during each loop iteration.

> [!tip] Further Reading
> * [Arduino Reference: `for` Loop](https://docs.arduino.cc/language-reference/en/structure/control-structure/for/)
> * [Arduino Reference: `map()` Math Library Function](https://docs.arduino.cc/language-reference/en/functions/math/map/)
> * [Arduino Reference: Compound Addition / Concatenation (`+=`)](https://docs.arduino.cc/language-reference/en/structure/compound-operators/compoundAddition/)

---

### Step 6: Implement the Main Control Loop (`PC 3.1, 4.1`)

Complete `loop()` in `src/main.cpp` to poll the joystick, enforce the `MIN_PORT` and `MAX_PORT` boundaries, and update the MiniTFT display whenever an input occurs:

```cpp
// Main control algorithm combining sequence, selection, and iteration (PC 4.1)
void loop() {
   String action = readInput();

  if (action == "UP" && currentPort < MAX_PORT) {
    currentPort++;
  } else if (action == "DOWN" && currentPort > MIN_PORT) {
    currentPort--;
  } else if (action == "A") {
    currentPort = 80; // Quick-jump to HTTP port
  }

  // Only redraw the screen when a button is pressed to prevent flicker
  if (action != "NONE") {
    String service = getServiceName(currentPort);
    String bar = buildLevelBar(currentPort);
    showOnScreen(
      "Port: " + String(currentPort),
      "Svc: " + service,
      bar
    );
  }
}
```

#### Line-by-Line Breakdown
* `void loop() {`: The built-in Arduino main loop function (`void` means it returns no value); once `setup()` finishes, the ESP32 calls `loop()` repeatedly forever.
* `String action = readInput();`: **Sequence (`PC 4.1`)**—calls the provided hardware helper and stores `"UP"`, `"DOWN"`, `"A"`, or `"NONE"` in a local `String`.
* `if (action == "UP" && currentPort < MAX_PORT)`: Checks **both** that the joystick was pushed up **and** (`&&`) that `currentPort` has not exceeded `500`.
* `currentPort++;` / `currentPort--;`: **Increment / decrement arithmetic operators (`PC 2.2`)** that add or subtract `1` from `currentPort`.
* `if (action != "NONE")`: Uses the **not-equal operator (`!=`)** so the MiniTFT screen only redraws when the user actually interacts with the hardware, eliminating display flicker.
* `"Port: " + String(currentPort)`: Converts the integer `currentPort` into text via `String()` so it can be joined (`+`) with `"Port: "`.

> [!tip] Further Reading
> * [Arduino Reference: `loop()` Function](https://docs.arduino.cc/language-reference/en/structure/sketch/loop/)
> * [Arduino Reference: Increment (`++`) & Decrement (`--`) Operators](https://docs.arduino.cc/language-reference/en/structure/compound-operators/increment/)
> * [Arduino Reference: `String()` Object & Concatenation](https://docs.arduino.cc/language-reference/en/variables/data-types/stringobject/)

---

### Step 7: Build, Upload & Verify in PlatformIO

1. Connect the `Feather ESP32` via USB.
2. In the VS Code bottom status bar, click the **PlatformIO: Upload** arrow icon (`→`) (or press `Ctrl + Alt + U`). PlatformIO automatically detects the ESP32 serial port, compiles `src/main.cpp`, and flashes the firmware.
3. Push the joystick **UP** and **DOWN** to verify the port increments/decrements and the `#` bar grows/shrinks.
4. Press **Button A** to confirm it jumps directly to Port `80` (`HTTP (Web)`).

> [!example] Assessment Evidence Checkpoint (Stage 1)
> Commit and push your PlatformIO project folder (`platformio.ini` and `src/main.cpp`) to your Git repository, ensuring all functions contain clear inline comments (`PC 2.5`).

---

## Part 2: Technical Explanation

### 1. PlatformIO Project Structure & Standard C++ (`#include <Arduino.h>`)

Unlike the basic Arduino `.ino` preprocessor, **PlatformIO** compiles standard C++ source files (`src/main.cpp`) using the full GCC toolchain:
* **`platformio.ini`:** Acts as a declarative manifest specifying the microcontroller target (`board = featheresp32`), framework (`arduino`), Serial Monitor baud rate (`monitor_speed = 115200`), and exact library dependencies (`lib_deps`).
* **`#include <Arduino.h>`:** Explicitly imports core Arduino types and functions (`String`, `map()`, `delay()`, `Serial`) required by standard C++ compilers.
* **Function Ordering:** In standard C++, helper functions (`readInput()`, `getServiceName()`, `buildLevelBar()`) must be declared above `setup()` and `loop()` (or given forward prototypes) so the compiler recognises them before they are called.

### 2. Variable Scope & Constants (`PC 2.3`)

In embedded C++, where you declare a variable determines its **scope** (where it can be accessed) and **lifetime** (how long it stays in SRAM):

* **Global Constants (`const int MIN_PORT = 1;`):** Declared outside any function at the top of `src/main.cpp`. Using `const` tells the compiler the value cannot change at runtime, preventing accidental overwrites and saving RAM.
* **Global State Variables (`int currentPort = 22;`):** Must persist across every cycle of `loop()`. If `currentPort` were declared inside `loop()`, it would reset to `22` every few milliseconds.
* **Local Variables (`String bar = "";`):** Declared inside `buildLevelBar()`. They are created when the function is called and destroyed as soon as the function returns, keeping memory usage clean and isolated.

### 3. Control Flow: Sequence, Selection & Iteration (`PC 3.1, 4.1`)

Every microcontroller program runs inside a continuous `loop()` function, combining three fundamental control structures:

```mermaid
flowchart TD
    A["Start loop()"] --> B["Sequence: Call readInput()"]
    B --> C{"Selection: Which button?"}
    C -- "UP & < MAX" --> D["currentPort++"]
    C -- "DOWN & > MIN" --> E["currentPort--"]
    C -- "Button A" --> F["currentPort = 80"]
    C -- "NONE" --> A
    D --> G["Call getServiceName() & buildLevelBar()"]
    E --> G
    F --> G
    G --> H["Iteration: for loop builds '#' bar"]
    H --> I["Sequence: showOnScreen()"]
    I --> A
```

* **Sequence:** Instructions execute top-to-bottom (read input $\rightarrow$ calculate string $\rightarrow$ draw screen).
* **Selection (`if / else if / else`):** Evaluates boolean conditions (`true` or `false`) to decide which branch of code executes. Checking `if (action != "NONE")` before calling `showOnScreen()` avoids unnecessary SPI screen redraws that would cause visible flickering.
* **Iteration (`for` loop):** Repeats a block of code a known number of times (`blocks`), dynamically assembling the `#` progress bar string without hardcoding 10 separate `if` statements.