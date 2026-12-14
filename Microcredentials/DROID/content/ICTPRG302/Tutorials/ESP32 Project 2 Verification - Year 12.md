---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject:
  - 12 Networking
---
# Year 12 Stage 2: Design, Debugging, Testing & Sign-Off Guide

> [!info] Purpose of This Guide
> 
> Writing code is only half of **ICTPRG302**. To earn competency for your **LEGO City Smart Traffic Light Controller**, you must also prove that you clarified requirements before coding, designed an algorithm, debugged variable values, executed structured hardware-in-the-loop tests, and obtained formal sign-off from your assessor.
> 
> **Assessed ICTPRG302 Criteria:** `1.1`, `1.2`, `5.1`, `5.2`, `5.3`, `6.1`, `6.3`, `6.4`, `6.5`

## Part 1: How-To Guide (Completing Your Verification Portfolio)

### Step 1: Record Specification Sign-Off (`PC 1.1, 1.2`)

Before coding Stage 2, confirm the LEGO City hardware pinout and software specifications with your teacher ("required personnel") and record them in your Git repository `README.md`:

|   |   |
|---|---|
|**Specification Item**|**Agreed Requirement**|
|**Client / Required Personnel**|`[Teacher Name]` (Year 12 Networking / Systems Lead)|
|**Microcontroller & Display**|`Adafruit ESP32-S3 Reverse TFT Feather` (built-in 240×135 ST7789 TFT + `D0`/`D1`/`D2` buttons).|
|**External LEGO Output Module**|**Jaycar XC3720 LED Traffic Light Module** (`R` $\rightarrow$ `GPIO 12`, `Y` $\rightarrow$ `GPIO 11`, `G` $\rightarrow$ `GPIO 10`, `GND` $\rightarrow$ `GND`) mounted in LEGO bricks.|
|**Flash Input File (`/intersections.txt`)**|CSV format `ZONE_NAME,GREEN_SEC,YELLOW_SEC` stored in internal `LittleFS` flash (no SD card).|
|**Safety Interlock Rule (`PC 3.2`)**|Emergency override forces **RED** in `SCHOOL-ZN` (`index 1`), and forces **GREEN** in all other zones.|
|**Coding Standards (`PC 1.2`)**|`camelCase` variables/functions, `UPPER_SNAKE_CASE` constants, header block, and inline comments.|

### Step 2: Document Your Pre-Code Algorithm (`PC 6.1`)

Include a clear flowchart or structured pseudocode in your Git repository showing how your Stage 2 firmware processes flash files, onboard buttons, and XC3720 traffic light outputs before compiling your final build:

```mermaid
flowchart TD
    Start(["Boot ESP32-S3 Reverse TFT"]) --> Mount["Mount LittleFS & Seed /intersections.txt"]
    Mount --> ReadFile["Open /intersections.txt (FILE_READ)"]
    ReadFile --> LoopLines{"More lines & count < 3?"}
    LoopLines -- "Yes" --> Validate{"Valid 2 commas & positive secs?"}
    Validate -- "No" --> Warn["Print Serial Warning & Skip"] --> LoopLines
    Validate -- "Yes" --> Store["Store in zoneNames, greenSeconds, yellowSeconds"] --> LoopLines
    LoopLines -- "No" --> Poll["Loop: Poll Onboard Buttons D0, D1, D2"]
    Poll --> BtnCheck{"Which Input?"}
    BtnCheck -- "D0 (NEXT)" --> Next["Increment currentIndex % count"] --> Eval
    BtnCheck -- "D1 (EMERGENCY)" --> Emerg["Invert emergencyOverride[idx]"] --> Eval
    BtnCheck -- "D2 (STEP)" --> Step["Cycle currentPhase (0->1->2->0)"] --> Eval
    Eval{"Compound Safety Interlock (&& / ||)"}
    Eval -- "Emergency && School Zone" --> Red["XC3720: RED ON (Halt)"]
    Eval -- "Emergency || Phase == 1" --> Green["XC3720: GREEN ON (Clear)"]
    Eval -- "Phase == 2" --> Yellow["XC3720: YELLOW ON (Caution)"]
    Eval -- "Phase == 0" --> RedNorm["XC3720: RED ON (Stop)"]
    Red --> Log["Update Reverse TFT & Append /traffic_log.txt"]
    Green --> Log
    Yellow --> Log
    RedNorm --> Log
    Log --> Poll
```

### Step 3: Perform & Capture Serial Debugging (`PC 5.1`)

To demonstrate **PC 5.1** (_Examine variable contents and use debugging techniques to detect and correct errors_):

1. Open the **PlatformIO Serial Monitor** (`🔌` icon in VS Code) at `115200` baud.
    
2. Temporarily add a `Serial.printf()` statement inside `loadZonesFromFile()` or `applySignalOutput()` to inspect parsed values (`c1`, `c2`, `parsedGreen`, `currentPhase[idx]`, and `emergencyOverride[idx]`).
    
3. Deliberately test—or capture a real instance of—a bug (such as omitting `line.trim()` so `\r` breaks `parsedYellow`, or using `||` instead of `&&` on the school-zone halt check).
    
4. **Capture Screenshot Evidence:** Include two screenshots in your repository:
    
    - **Before fix:** Serial Monitor variable dump showing the unexpected variable value or skipped line warning.
        
    - **After fix:** Corrected code and clean Serial Monitor output (`Loaded 3 valid LEGO City intersection(s)`).
        

### Step 4: Execute & Document Your 4-Case Hardware Test Plan (`PC 5.2, 5.3, 6.3`)

Run each test case below on your assembled **ESP32-S3 Reverse TFT + Jaycar XC3720 Traffic Light + LEGO City** build, record the actual observed results, and attach photos/screenshots:

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|**Test ID**|**Test Scenario**|**Input / Action Taken**|**Expected Result**|**Actual Result**|**Pass/Fail**|
|**TC-01**|**Normal Traffic Light Cycle**|Select `MAIN-ST` (`index 0`) and press `Button D2` (`STEP`) three times.|XC3720 LEDs step sequentially `GREEN` $\rightarrow$ `YELLOW` $\rightarrow$ `RED`; Reverse TFT updates each time.||`[ ]`|
|**TC-02**|**Compound School-Zone Halt (`PC 3.2`)**|Press `Button D0` (`NEXT`) to select `SCHOOL-ZN` (`index 1`), then press `Button D1` (`EMERGENCY`).|Compound `&&` rule forces XC3720 **RED LED ON**; Reverse TFT shows `RED (SCHOOL HALT!)`.||`[ ]`|
|**TC-03**|**Sequential Flash Event Logging (`PC 4.3`)**|Send `L` in PlatformIO Serial Monitor (`115200` baud) after testing `TC-01` and `TC-02`.|Serial Monitor prints sequential `/traffic_log.txt` records matching every button press.||`[ ]`|
|**TC-04**|**Malformed CSV Resilience**|Add a broken line (`BAD_ZONE_NO_COMMAS`) to `/intersections.txt` and reboot the ESP32-S3.|Serial Monitor logs a warning, skips the corrupt line, and runs normally with valid zones.||`[ ]`|

### Step 5: Live Demonstration & Assessor Sign-Off (`PC 6.4, 6.5`)

Present your working **LEGO City Smart Traffic Light Controller** to your teacher:

1. Show your pre-code algorithm and completed Test Plan (`TC-01` to `TC-04`).
    
2. Demonstrate live button control (`D0`/`D1`/`D2`), physical Red/Yellow/Green LED switching on the Jaycar XC3720 module inside your LEGO build, and `/traffic_log.txt` output in the PlatformIO Serial Monitor.
    
3. Record your teacher's feedback and obtain formal sign-off below.
    

|   |   |
|---|---|
|**Sign-Off Field**|**Details**|
|**Student Name**||
|**Git Repository URL**||
|**Assessor Feedback (`PC 6.5`)**||
|**Assessor Signature & Date**||

## Part 2: Technical Explanation

### 1. Hardware-in-the-Loop (HIL) Testing (`PC 5.2, 5.3`)

When code controls physical outputs like the **Jaycar XC3720 LED Traffic Light Module**, software logic errors can cause real-world safety hazards (such as green lights in conflicting directions or failing to halt traffic in a school zone). **Hardware-in-the-Loop (HIL) testing** verifies both the software state (`currentPhase[]` and Serial log entries) and the physical electrical output (verifying that `GPIO 12`, `GPIO 11`, and `GPIO 10` illuminate the exact expected LEDs) across normal and boundary conditions.

### 2. Traceability Across the Software Lifecycle (`PC 1.1` $\rightarrow$ `6.5`)

Every stage of ICTPRG302 links directly to the next:

- **Specifications (`1.1–1.2`)** lock down GPIO pin assignments (`12`, `11`, `10`) and safety interlock rules before wiring begins.
    
- **Algorithm Design (`6.1`)** maps out the state machine and compound boolean checks (`&&`, `||`, `!`) visually.
    
- **Test Cases (`5.2–5.3`)** prove that the finished firmware (`6.2`) satisfies every initial specification (`6.3`) prior to final demonstration and sign-off (`6.4–6.5`).