---
competency: ICTPRG302
isCurrent: true
needsUpdating: false
---

# VET Assessment Task Mapping: DROID.2 – ICTPRG302

> [!info] Purpose of This Document
> This document maps the **VET Assessment Task (`DROID.2 – ICTPRG302 Apply introductory programming techniques`)** for **ICT30120 Certificate III in Information Technology** (RTO 88000 – South Canberra Schools Vocational Training) directly to:
> 1. **Stage 1 Project (Programming Fundamentals)**
> 2. **Stage 2 Project (Capstone Application & File I/O)**
> 3. **Verification, Unit Testing & IDE Observation Portfolio**
>
> It covers all three delivery tracks created in this curriculum suite so assessors and moderators can verify complete compliance across every cohort.

---

## 1. Cohort & Project Track Overview

Each cohort completes **two sequential 2-week projects** (4 weeks total) plus a structured **Verification, Testing & Sign-Off Guide**, mirroring the competency split used in DROID assessment mapping:

| Cohort / Stream | Hardware & Environment | Stage 1 Project (Weeks 1–2) | Stage 2 Project (Weeks 3–4) | Verification & Testing Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Year 11 Networking & Security** | `Adafruit Feather ESP32` + `MiniTFT Joystick Wing` + `FeatherWing EPD` (VS Code + PlatformIO) | **Port & Signal Bar Tool** (`ictprg302_stage1_tutorial.md`) | **Network Status Badge & Flash Logger** (`ictprg302_stage2_tutorial.md`) | `ictprg302_stage2_verification_guide.md` |
| **Year 12 Networking & Security** | `Adafruit ESP32-S3 Reverse TFT Feather` + `Jaycar XC3720 Traffic Light` + LEGO Bricks (VS Code + PlatformIO) | **Reverse TFT Port & Range Visualiser** (`y12_ictprg302_stage1_tutorial.md`) | **LEGO City Smart Traffic Light Controller** (`y12_ictprg302_stage2_tutorial.md`) | `y12_ictprg302_stage2_verification_guide.md` |
| **Robotics & Mechatronics** | Workstation Python 3 $\rightarrow$ `Adafruit Feather RP2040 RFM95` + `2.9" Tri-Color e-Paper Wing (SSD1680)` (CircuitPython 11) | **Rover Telemetry & Battery Calculator** (`robotics_ictprg302_stage1_python.md`) | **Field Rover Node & Tri-Color e-Paper Badge** (`robotics_ictprg302_stage2_circuitpython.md`) | `robotics_ictprg302_stage2_verification_guide.md` |

---

## 2. Master ICTPRG302 Performance Criteria Matrix

This matrix maps every Element and Performance Criterion (`1.1` through `6.5`) listed in the **VET Assessment Task – DROID.2 – ICTPRG302** document against **Project 1**, **Project 2**, and the **Verification / Testing / Observation** artefacts.

| Element                                              | Performance Criterion                                                                                       | Project 1 (Fundamentals) | Project 2 (Application) | Verification, Unit Tests & Observation |
| :--------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- | :----------------------: | :---------------------: | :------------------------------------: |
| **1. Establish application task**                    | **1.1** Clarify task with required personnel                                                                |            —             |         **Yes**         |      **Yes** (Step 1 Spec Table)       |
|                                                      | **1.2** Identify design specifications, programming standards and guidelines according to task requirements |            —             |         **Yes**         |  **Yes** (Step 1 Spec & Style Rules)   |
| **2. Apply language syntax and layout**              | **2.1** Apply basic language syntax rules                                                                   |         **Yes**          |     *(Reinforced)*      |                   —                    |
|                                                      | **2.2** Create code using language data types, operators and expressions                                    |         **Yes**          |     *(Reinforced)*      |                   —                    |
|                                                      | **2.3** Apply variables and variable scope                                                                  |         **Yes**          |     *(Reinforced)*      |                   —                    |
|                                                      | **2.4** Use program library functions                                                                       |         **Yes**          |     *(Reinforced)*      |                   —                    |
|                                                      | **2.5** Clarify meaning of code using commenting techniques                                                 |         **Yes**          |     *(Reinforced)*      |                   —                    |
| **3. Apply control structures**                      | **3.1** Apply language syntax in sequence, selection and iteration constructs                               |         **Yes**          |     *(Reinforced)*      |                   —                    |
|                                                      | **3.2** Create expressions in selection and iteration constructs using logical operators                    |            —             |         **Yes**         |      **Yes** (`TC-02` Alert Test)      |
| **4. Code using standard programming algorithms**    | **4.1** Develop algorithms using sequence, selection and iteration constructs                               |         **Yes**          |     *(Reinforced)*      |                   —                    |
|                                                      | **4.2** Create and use data structures                                                                      |            —             |         **Yes**         |                   —                    |
|                                                      | **4.3** Code standard sequential access algorithms used in reading and writing text files                   |            —             |         **Yes**         |   **Yes** (`TC-03` Log Verification)   |
|                                                      | **4.4** Apply string manipulation                                                                           |            —             |         **Yes**         | **Yes** (`TC-04` Malformed Input Test) |
| **5. Test code**                                     | **5.1** Examine variable contents and use debugging techniques to detect and correct errors                 |            —             |         **Yes**         |  **Yes** (Step 3 Observation / Trace)  |
|                                                      | **5.2** Create and conduct simple tests and confirm code meets design specification                         |            —             |            —            |   **Yes** (Step 4 4-Case Test Plan)    |
|                                                      | **5.3** Document actions carried out and results of tests performed                                         |            —             |            —            |  **Yes** (Step 4 Test Results Table)   |
| **6. Create a simple application and seek feedback** | **6.1** Design an algorithm in response to basic program specifications                                     |            —             |         **Yes**         |  **Yes** (Step 2 Pre-Code Flowchart)   |
|                                                      | **6.2** Develop application to meet program specification                                                   |            —             |         **Yes**         |                   —                    |
|                                                      | **6.3** Confirm application meets initial specifications                                                    |            —             |            —            |   **Yes** (Step 4 Spec Confirmation)   |
|                                                      | **6.4** Present application to required personnel                                                           |            —             |         **Yes**         |       **Yes** (Step 5 Live Demo)       |
|                                                      | **6.5** Obtain feedback and sign off from required personnel                                                |            —             |         **Yes**         |   **Yes** (Step 5 Assessor Sign-Off)   |

---

## 3. Detailed Mapping to VET Assessment Task Instructions

The **VET Assessment Task (`DROID.2`)** specifies three assessment components: **Practical Work**, **Unit Tests**, and **Observational**. Below is the exact evidence produced by students for each instruction.

### A. Practical Work Evidence Mapping

| Assessment Task Instruction | PC | Year 11 Networking Evidence | Year 12 Networking (LEGO City) Evidence | Robotics & Mechatronics Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Flowchart or Pseudocode written to describe the logic of the project.** | `1.1, 1.2, 6.1` | Mermaid flowchart & specification table in `ictprg302_stage2_verification_guide.md` approved before Stage 2 build. | Mermaid flowchart & XC3720 pinout/safety specification table in `y12_ictprg302_stage2_verification_guide.md`. | Mermaid flowchart & tri-color e-Paper/CSV spec table in `robotics_ictprg302_stage2_verification_guide.md`. |
| **Submitted code includes `if/then` clause and loops using logical operators (`<`, `>`, `&&`, `\|\|`, `!`).** | `3.1, 3.2` | **Stage 1:** `if/else if` service lookup, `for` bar loop, `currentPort < MAX_PORT`.<br>**Stage 2:** `while (file.available() && ...)` and compound gateway alert `(!hostOnline[idx] && idx == 0)`. | **Stage 1:** `if/else if` service classifier, `for` gauge loop.<br>**Stage 2:** `while (file.available() && ...)` and school-zone halt interlock `(emergencyOverride[idx] && idx == 1)`. | **Stage 1:** `if/elif/else` obstacle classifier, `for` battery bar, `while choice != "0"`.<br>**Stage 2:** Compound hazard alert `(battery_low and active["x"] > 100) or ...`. |
| **Submitted code includes an array/list or dictionary.** | `4.2` | Parallel 1D arrays in `src/main.cpp`: `hostNames[]`, `hostIPs[]`, `hostOnline[]`. | Parallel 1D arrays in `src/main.cpp`: `zoneNames[]`, `greenSeconds[]`, `yellowSeconds[]`, `currentPhase[]`, `emergencyOverride[]`. | Python list of dictionaries in `code.py`: `waypoints = [{"name": ..., "x": ..., "y": ...}]`. |
| **Submitted code reads and writes text to a text file.** | `4.3` | Sequential `LittleFS` flash I/O (no SD card): reads `/hosts.txt` (`FILE_READ`) and appends to `/log.txt` (`FILE_APPEND`). | Sequential `LittleFS` flash I/O (no SD card): reads `/intersections.txt` (`FILE_READ`) and appends to `/traffic_log.txt` (`FILE_APPEND`). | Sequential `CIRCUITPY` flash I/O (no SD card): reads `/waypoints.txt` (`open(..., "r")`) and appends to `/mission_log.txt` (`open(..., "a")`). |
| **Submitted code demonstrates string manipulation.** | `4.4` | `.trim()`, `.indexOf(',')`, `.substring()`, `.charAt()`, and `+` concatenation when parsing CSV hosts and formatting logs. | `.trim()`, `.indexOf(',', c1 + 1)`, `.substring()`, `.toInt()`, and `+` concatenation when parsing intersection CSV rows. | `.strip()`, `.split(",")`, `.upper()`, `.isdigit()`, and f-string formatting when parsing waypoint CSV records. |
| **Practical Work submitted via GitHub & Google Classroom.** | `6.2, 6.4` | Both Stage 1 and Stage 2 PlatformIO projects (`platformio.ini`, `src/main.cpp`, verification guide) pushed to GitHub and submitted to Google Classroom (`bpkifzza`). | Both Stage 1 and Stage 2 PlatformIO projects pushed to GitHub alongside photos/video of the LEGO City XC3720 build. | Both `stage1_python/telemetry_calc.py` and Stage 2 `code.py` + verification guide pushed to GitHub and submitted to Google Classroom. |
| **Instructor confirms practical work meets requirements.** | `6.5` | Completed Assessor Sign-Off table (`PC 6.5`) in Verification Guide + Teacher Observation Checklist. | Completed Assessor Sign-Off table (`PC 6.5`) in Verification Guide + Teacher Observation Checklist. | Completed Assessor Sign-Off table (`PC 6.5`) in Verification Guide + Teacher Observation Checklist. |

---

### B. Unit Tests & Functional Verification Mapping (`PC 5.2, 5.3, 6.3`)

| Assessment Task Instruction | PC | How Verification Guides Satisfy Requirement |
| :--- | :--- | :--- |
| **Complete the Unit Test and submit evidence (report/screenshot) indicating that it has passed all tests.** | `5.2, 5.3, 6.3` | Step 4 of each cohort's **Verification, Testing & Sign-Off Guide** provides a structured **4-Case Test Plan (`TC-01` to `TC-04`)** covering:<br>• **TC-01 (Normal Operation):** Valid state navigation & hardware output response.<br>• **TC-02 (Compound Logic Boundary):** Verifying compound boolean rules (`&&` / `\|\|` / `and` / `or`).<br>• **TC-03 (Sequential File Persistence):** Inspecting `/log.txt`, `/traffic_log.txt`, or `/mission_log.txt` via Serial Monitor.<br>• **TC-04 (Error / Malformed Input Handling):** Injecting a broken CSV line without commas and verifying graceful warning/skip behavior plus zero-power e-Paper retention (where applicable).<br><br>Students record **Actual Results**, mark **Pass/Fail**, and attach Serial Monitor screenshots and hardware photos to their GitHub/Classroom submission. |

---

### C. Observational Assessment Mapping (`PC 5.1`)

| Assessment Task Instruction | PC | In-Class Observation & IDE Execution Notes |
| :--- | :--- | :--- |
| **In the IDE: insert a breakpoint, execute the project so that it halts at the breakpoint, monitor variable values, and use Step Into and Step Over functions.** | `5.1` | **1. Hardware / Native IDE Debugging (`VS Code`):**<br>• **Robotics Stage 1 (Pure Python) & Year 12 ESP32-S3 (Built-in USB JTAG):** Students set a breakpoint directly in VS Code, run the debugger (`F5`), inspect local/global variables in the **Variables** watch pane, and demonstrate **Step Into (`F11`)** and **Step Over (`F10`)** during teacher observation.<br>• **Year 11 Feather ESP32 (Standard USB-UART without external JTAG probe):** Students either run their CSV parser helper inside a VS Code desktop/PlatformIO `native` debug session to demonstrate live breakpoints/Step Into/Step Over, **and** capture before/after **Serial Monitor (`115200` baud)** variable dumps (`Step 3` of the Verification Guide) showing how inspecting raw strings (e.g., missing `.trim()` on `\r`) detects and fixes bugs. |

---

## 4. Knowledge Evidence Coverage Check

| ICTPRG302 Knowledge Evidence | Where Taught & Assessed Across the Suite |
| :--- | :--- |
| **The development of small-sized applications** | End-to-end delivery of Stage 1 utility and Stage 2 multi-file hardware/software application (`PC 6.1–6.5`). |
| **Basic data structures** | 1D parallel arrays in C++ (`hostNames[]`, `zoneNames[]`) and lists of dictionaries in Python (`waypoints[]`) (`PC 4.2`). |
| **Language data types, operators, expressions and variables** | Explicit coverage in Stage 1 Steps 3–6 (`int`, `float`, `bool`, `String`/`str`, arithmetic, relational, and assignment operators) (`PC 2.2, 2.3`). |
| **Basic language syntax rules** | Standard C++ (`#include <Arduino.h>`, semicolons, braces) and Python 3 / CircuitPython 11 (4-space indentation, colons) (`PC 2.1`). |
| **Sequence, selection and iteration constructs** | Stage 1 & 2 control loops (`if/else if/else`, `for`, `while`) illustrated with Mermaid flowcharts (`PC 3.1, 3.2, 4.1`). |
| **Commenting techniques** | Header documentation blocks/docstrings and inline comments explaining non-obvious logic (`PC 2.5`). |
| **Debugging techniques** | VS Code breakpoints/stepping + instrumented Serial Monitor / REPL variable tracing (`PC 5.1`). |
| **Application testing methods** | Normal, boundary, compound-logic, and malformed-input test cases (`TC-01` to `TC-04`) (`PC 5.2, 5.3, 6.3`). |
| **Industry programming standards and guidelines** | Documented naming conventions (`camelCase` / `snake_case`, `UPPER_SNAKE_CASE` constants), `platformio.ini` dependency manifests, and Git version control (`PC 1.2`). |
