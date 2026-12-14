---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject:
  - 11 Networking
---

# Stage 2: Design, Debugging, Testing & Sign-Off Guide

> \[!info\] Purpose of This Guide
> Writing code is only half of **ICTPRG302**. To be deemed competent, you must also prove that you clarified requirements before coding, designed an algorithm, debugged variable values, executed structured tests, and obtained formal sign-off from your assessor.
>
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `5.1`, `5.2`, `5.3`, `6.1`, `6.3`, `6.4`, `6.5`

## Part 1: How-To Guide (Completing Your Verification Portfolio)

### Step 1: Record Specification Sign-Off (`PC 1.1, 1.2`)

Before coding Stage 2, confirm the project requirements with your teacher ("required personnel") and record the agreed parameters in your portfolio README or worksheet:

| Specification Item                   | Agreed Requirement                                                                                           |     |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ | --- |
| **Client / Required Personnel**      | `[Teacher Name]` (Network Operations Lead)                                                                   |     |
| **Target Input File (`/hosts.txt`)** | Comma-separated `HOSTNAME,IPV4_ADDRESS` lines stored in `LittleFS` flash (max 3 hosts).                      |     |
| **e-Paper Badge Output Fields**      | Hostname (Size 2), IP Address (Size 1), `ONLINE`/`OFFLINE` State (Size 2), Alert Banner (Size 1).            |     |
| **Alert Trigger Rules (`PC 3.2`)**   | Critical alert if `GATEWAY` (index `0`) is offline; Warning if any other node is offline or DNS is selected. |     |
| **Coding Standards (`PC 1.2`)**      | CamelCase variable/function names, `UPPER_SNAKE_CASE` constants, header block, and inline comments.          |     |

### Step 2: Document Your Pre-Code Algorithm (`PC 6.1`)

Include a clear flowchart or structured pseudocode in your Git repository showing how your Stage 2 program processes inputs and files before you compile your final build:

```mermaid
flowchart TD
    Start(["Boot ESP32"]) --> Mount["Mount LittleFS & Seed /hosts.txt if missing"]
    Mount --> ReadFile["Open /hosts.txt (FILE_READ)"]
    ReadFile --> LoopLines{"More lines & count < 3?"}
    LoopLines -- "Yes" --> Validate{"Valid comma & IPv4 format?"}
    Validate -- "No" --> Warn["Print Serial Warning & Skip"] --> LoopLines
    Validate -- "Yes" --> Store["Store in hostNames[] & hostIPs[]"] --> LoopLines
    LoopLines -- "No" --> Poll["Loop: Read Joystick / Buttons"]
    Poll --> BtnCheck{"Which Input?"}
    BtnCheck -- "UP / DOWN" --> Nav["Update currentIndex & Refresh TFT"] --> Poll
    BtnCheck -- "Button A" --> Toggle["Invert hostOnline[currentIndex] & Refresh TFT"] --> Poll
    BtnCheck -- "Button B" --> AlertEval["Evaluate Compound Alert (&& / ||)"]
    AlertEval --> Publish["Draw to e-Paper & Append to /log.txt"] --> Poll

```

### Step 3: Perform & Capture Serial Debugging (`PC 5.1`)

To demonstrate **PC 5.1** (*Examine variable contents and use debugging techniques to detect and correct errors*):

1. Open the Arduino **Serial Monitor** at `115200` baud.

2. Temporarily add a debug print statement inside `loadHostsFromFile()` or `loop()` to inspect raw variable contents (for example, printing `commaPos`, `parsedName`, `parsedIP`, and `currentIndex` before and after `.trim()`).

3. Deliberately introduce—or capture a real instance of—a bug (such as omitting `line.trim()` so `\r` breaks `isValidIPFormat()`, or using `||` instead of `&&` in the gateway alert).

4. **Capture Screenshot Evidence:** Take two screenshots showing:

   * **Before fix:** Serial Monitor variable dump showing the unexpected value or warning.

   * **After fix:** Corrected code and clean Serial Monitor output (`Loaded 3 valid host(s)`).

### Step 4: Execute & Document Your 4-Case Test Plan (`PC 5.2, 5.3, 6.3`)

Run each test case below on your physical Feather ESP32 hardware, record the actual observed results, and attach screenshots of the Serial Monitor (`'L'` log dump) and photos of the e-Paper display:

| Test ID | Test Scenario | Input / Action Taken | Expected Result | Actual Result | Pass/Fail | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **TC-01** | **Valid Host Navigation & Toggle** | Press `DOWN` twice to reach `WEB-HOST`, then press `Button A`. | MiniTFT updates hostname/IP and toggles `State: OFFLINE`. |  | `[ ]` | 
| **TC-02** | **Compound Critical Alert (`PC 3.2`)** | Select `GATEWAY` (index `0`), press `Button A` (`OFFLINE`), then press `Button B`. | e-Paper displays `STATE: OFFLINE` and `! CRITICAL: GATEWAY DOWN !`. |  | `[ ]` | 
| **TC-03** | **Sequential Flash Logging (`PC 4.3`)** | Send `L` in Serial Monitor (`115200` baud) after pressing `Button B` twice. | Serial Monitor prints sequential `/log.txt` entries matching actions. |  | `[ ]` | 
| **TC-04** | **Malformed Input Resilience & Persistence** | Add a broken line (`BAD_LINE_NO_COMMA`) to `/hosts.txt`, reboot, and unplug USB after e-Paper update. | Serial Monitor logs warning and skips bad line; e-Paper retains image with zero power. |  | `[ ]` | 

### Step 5: Live Demonstration & Assessor Sign-Off (`PC 6.4, 6.5`)

Present your working prototype to your teacher:

1. Show your pre-code algorithm and completed Test Plan (`TC-01` to `TC-04`).

2. Demonstrate live navigation on the MiniTFT, e-Paper badge updates, and `/log.txt` output in the Serial Monitor.

3. Record your teacher's feedback and obtain formal sign-off below.

| Sign-Off Field | Details | 
| ----- | ----- | 
| **Student Name** |  | 
| **Git Repository URL** |  | 
| **Assessor Feedback (`PC 6.5`)** |  | 
| **Assessor Signature & Date** |  | 

## Part 2: Technical Explanation

### 1. Why Structured Testing & Boundary Cases Matter (`PC 5.2, 5.3`)

Testing only the "happy path" (when input files are formatted perfectly) hides critical software defects. In embedded systems like the ESP32, an unhandled edge case—such as an empty configuration file causing `currentIndex % 0`—triggers a hardware **CPU Exception (Guru Meditation Error)** that immediately reboots the microcontroller. Testing **boundary and malformed cases** (`TC-04`) verifies that your validation logic isolates bad data before it reaches sensitive operations.

### 2. Embedded Debugging Without a Hardware JTAG Probe (`PC 5.1`)

Desktop IDEs let you pause execution with graphical breakpoints, whereas basic USB-serial ESP32 setups rely on **instrumented Serial tracing** (`Serial.printf()`). Printing variable boundaries, string lengths (`line.length()`), and delimiter indices (`commaPos`) exposes invisible characters like carriage returns (`\r`, ASCII `13`) that otherwise make two visually identical strings evaluate as unequal (`!=`).

### 3. Traceability Across the Software Lifecycle (`PC 1.1` $\rightarrow$ `6.5`)

Every stage of ICTPRG302 links directly to the next:

* **Specifications (`1.1–1.2`)** define what "correct" looks like.

* **Algorithm Design (`6.1`)** plans the logic before syntax errors get in the way.

* **Test Cases (`5.2–5.3`)** prove that the finished code (`6.2`) satisfies every initial specification (`6.3`) prior to client sign-off (`6.4–6.5`).