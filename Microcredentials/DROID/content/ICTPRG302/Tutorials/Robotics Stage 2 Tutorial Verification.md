---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject: Robotics
---

# Stage 2: Design, Debugging, Testing & Sign-Off Guide

> [!info] Purpose of This Guide
> Writing code is only half of **ICTPRG302**. To be deemed competent for your **Field Rover Node & Tri-Color e-Paper Badge**, you must also prove that you clarified requirements before coding, designed an algorithm, debugged variable contents, executed structured hardware-in-the-loop tests, and obtained formal sign-off from your assessor.
>
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `5.1`, `5.2`, `5.3`, `6.1`, `6.3`, `6.4`, `6.5`

---

## Part 1: How-To Guide (Completing Your Verification Portfolio)

### Step 1: Record Specification Sign-Off (`PC 1.1, 1.2`)

Before coding Stage 2, confirm the rover hardware setup and software rules with your teacher ("required personnel") and record them in your Git repository `README.md`:

| Specification Item | Agreed Requirement |
| :--- | :--- |
| **Client / Required Personnel** | `[Teacher Name]` (Robotics & Mechatronics Lead) |
| **Microcontroller & Display** | `Adafruit Feather RP2040 RFM95` + `2.9" Tri-Color eInk FeatherWing (SSD1680, 296×128)`. |
| **Input File (`/waypoints.txt`)** | CSV format `WAYPOINT_NAME,GRID_X,GRID_Y` stored on `CIRCUITPY` onboard flash (no SD card). |
| **e-Paper Badge Output Fields** | Waypoint Name (Header), Grid X/Y Coordinates, Rover Status, and **RED** Critical Alert highlight. |
| **Compound Safety Rule (`PC 3.2`)** | Red Alert if `(battery_low and x > 100)` or `(battery_low and name == "CRATER-RIM")`. |
| **Coding Standards (`PC 1.2`)** | PEP 8 `snake_case` functions/variables, `UPPER_SNAKE_CASE` constants, docstrings, and inline comments. |

---

### Step 2: Document Your Pre-Code Algorithm (`PC 6.1`)

Include a clear flowchart or structured pseudocode in your Git repository showing how your Stage 2 CircuitPython program processes `/waypoints.txt`, FeatherWing buttons, and e-Paper/radio outputs before your final build:

```mermaid
flowchart TD
    Start(["Boot Feather RP2040 RFM95"]) --> ReadWP["Open /waypoints.txt ('r')"]
    ReadWP --> LoopLines{"More lines in file?"}
    LoopLines -- "Yes" --> Valid{"3 CSV parts & numeric X/Y?"}
    Valid -- "No" --> Warn["Print Serial Warning & Skip"] --> LoopLines
    Valid -- "Yes" --> Append["Append dict to waypoints[]"] --> LoopLines
    LoopLines -- "No" --> Poll["Loop: Poll FeatherWing Buttons"]
    Poll --> Btn{"Which Button?"}
    Btn -- "NEXT" --> Inc["current_index = (idx + 1) % len"] --> Poll
    Btn -- "FAULT" --> Flip["battery_low = not battery_low"] --> Poll
    Btn -- "PUBLISH" --> Eval{"Compound Alert? (and / or)"}
    Eval -- "True" --> RedOut["Set RED Alert Status"]
    Eval -- "False" --> NormOut["Set Nominal / Local Warn Status"]
    RedOut --> Outputs["TX RFM95 + Refresh Tri-Color EPD + Append /mission_log.txt"]
    NormOut --> Outputs
    Outputs --> Poll
```

---

### Step 3: Perform & Capture REPL / Serial Debugging (`PC 5.1`)

To demonstrate **PC 5.1** (*Examine variable contents and use debugging techniques to detect and correct errors*):
1. Open the **Serial Monitor** in VS Code (`115200` baud) connected to your Feather RP2040 RFM95.
2. Temporarily add a `print()` statement inside `load_waypoints()` or the `PUBLISH` branch to inspect raw variable contents (such as `repr(raw_line)`, `parts`, `battery_low`, and `remote_low_batt`).
3. Deliberately test—or capture a real instance of—a bug (such as forgetting `.strip()` so `"88\r\n".isdigit()` evaluates to `False`, or using `or` instead of `and` on `remote_low_batt`).
4. **Capture Screenshot Evidence:** Include two screenshots in your Git repository:
   * **Before fix:** Serial Monitor variable dump showing the unexpected `False` / skipped waypoint warning.
   * **After fix:** Corrected code and clean Serial Monitor output (`Loaded 3 valid waypoint(s)`).

---

### Step 4: Execute & Document Your 4-Case Hardware Test Plan (`PC 5.2, 5.3, 6.3`)

Run each test case below on your physical **Feather RP2040 RFM95 + 2.9" Tri-Color e-Paper FeatherWing**, record the actual observed results, and attach photos/screenshots:

| Test ID | Test Scenario | Input / Action Taken | Expected Result | Actual Result | Pass/Fail |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Nominal Waypoint Publish** | Select `BASE-CAMP (10, 25)` with `battery_low = False`, press `PUBLISH`. | Serial prints RFM95 TX; e-Paper refreshes in Black/White showing `STATUS: NOMINAL OK`. | | `[ ]` |
| **TC-02** | **Compound Red Alert (`PC 3.2`)** | Select `CRATER-RIM (145, 88)`, press `FAULT` (`battery_low = True`), press `PUBLISH`. | Compound `and` triggers **RED** header/status (`ALERT: RTB LOW BATT!`) on tri-color e-Paper. | | `[ ]` |
| **TC-03** | **Sequential Flash Logging (`PC 4.3`)** | Inspect `/mission_log.txt` output in Serial Monitor after running `TC-01` and `TC-02`. | `/mission_log.txt` contains both sequential entries in exact execution order. | | `[ ]` |
| **TC-04** | **Malformed CSV & Zero-Power Persistence** | Add `CORRUPT_LINE_NO_COMMAS` to `/waypoints.txt`, reload, then unplug USB after e-Paper refresh. | Serial logs warning and skips broken line; e-Paper retains image with USB unplugged. | | `[ ]` |

---

### Step 5: Live Demonstration & Assessor Sign-Off (`PC 6.4, 6.5`)

Present your working **Field Rover Node & Tri-Color e-Paper Badge** to your teacher:
1. Show your pre-code flowchart and completed Test Plan (`TC-01` to `TC-04`).
2. Demonstrate button navigation, compound **RED** alert rendering on the 2.9" Tri-Color e-Paper FeatherWing, RFM95 packet transmission in the Serial Monitor, and zero-power display retention.
3. Record your teacher's feedback and obtain formal sign-off below.

| Sign-Off Field | Details |
| :--- | :--- |
| **Student Name** | |
| **Git Repository URL** | |
| **Assessor Feedback (`PC 6.5`)** | |
| **Assessor Signature & Date** | |

---

## Part 2: Technical Explanation

### 1. Hardware-in-the-Loop (HIL) Testing (`PC 5.2, 5.3`)

Testing embedded robotics code requires verifying both internal software states (Serial Monitor logs and `/mission_log.txt` entries) and physical hardware outputs (Black/White/Red pigment transitions on the `SSD1680` e-Paper display and `915 MHz` RFM95 packet transmissions). Running boundary tests (`TC-04`) ensures malformed waypoint files cannot crash the rover mid-mission.

### 2. Traceability Across the Software Lifecycle (`PC 1.1` $\rightarrow$ `6.5`)

Every stage of ICTPRG302 links directly to the next:
* **Specifications (`1.1–1.2`)** lock down CSV formats, button mappings, and compound safety rules before coding begins.
* **Algorithm Design (`6.1`)** maps out the file-reading loop and compound boolean checks visually.
* **Test Cases (`5.2–5.3`)** prove that the finished CircuitPython firmware (`6.2`) satisfies every initial specification (`6.3`) prior to final demonstration and sign-off (`6.4–6.5`).