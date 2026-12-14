---
competency: ICTPRG302
isCurrent: true
needsUpdating: true
subject: Robotics
---

# Stage 1: Robotics Telemetry & Battery Calculator (Pure Python)

> [!info] Welcome to Robotics Programming!
> Whether you have coded before or this is your very first program, Stage 1 is designed to get you comfortable with **Python** on your workstation before we move onto microcontroller hardware in Stage 2. You will build a terminal-based **Robotics Telemetry & Battery Runtime Calculator** using pure Python—with zero external hardware, zero file reading, and zero extra libraries to install.
>
> **Duration:** 2 Weeks  
> **Language:** Pure Python 3 (Standard Library only)  
> **Assessed ICTPRG302 Criteria:** `2.1`, `2.2`, `2.3`, `2.4`, `2.5`, `3.1`, `4.1`

---

## Part 1: How-To Guide

### Prerequisites

* Workstation running Ubuntu/Linux, Windows, or macOS with **Python 3** and **VS Code** installed.
* Your forked and cloned course Git repository open in VS Code.

---

### Step 0: Clone the repository

Follow the instructions here to [[Clone]] your [[Repository]]:

[[Robotics Project 1 - Clone Repository]]

---
### Step 1: Set Up Your Project File & Provided Starter Boilerplate

1. Open your cloned Git repository folder in **VS Code**.
2. Create a new folder named `stage1_python` and inside it create a file named `telemetry_calc.py`.
3. Paste the **Provided Starter Boilerplate** below into `telemetry_calc.py`. Notice how the `get_menu_choice()` and `display_banner()` helper functions are already written for you so you can focus on core Python logic.

```python
# ================= PROVIDED STARTER BOILERPLATE ==================
import math

def display_banner():
    print("\n==========================================")
    print("   ROVER TELEMETRY & BATTERY CALCULATOR   ")
    print("==========================================")

def get_menu_choice():
    print("\n[1] Estimate Battery Runtime")
    print("[2] Classify Rover Distance Zone")
    print("[0] Exit Simulator")
    return input("Select an option (0-2): ")
# =================================================================
```

> [!example] Checkpoint 1
> Open the VS Code Terminal (`Ctrl + ~`), navigate into `stage1_python`, and run `python3 telemetry_calc.py` to confirm Python 3 executes cleanly without errors.

---

### Step 2: Add Header Comments & Global Constants (`PC 2.1, 2.2, 2.3, 2.5`)

1. At the very top of `telemetry_calc.py` (above `import math`), add a structured **docstring** (`""" ... """`) recording your name, competency code, and program purpose (`PC 2.5`).
2. Below the boilerplate section, define your **global constants** (`PC 2.3`) using `UPPER_SNAKE_CASE` so your rover's hardware limits are clearly documented in one place:

```python
"""
Author: [Your Name]
Subject: Robotics & Mechatronics
Competency: ICTPRG302 - Stage 1 (Pure Python)
Description: Terminal calculator estimating rover battery runtime and sensor distance zones.
"""

# ================= STUDENT CODE SECTION ==========================
# Global constants define fixed rover specifications (PC 2.3)
BATTERY_CAPACITY_MAH = 2200
IDLE_CURRENT_MA      = 150
MIN_SAFE_VOLTAGE     = 3.3
MAX_RANGE_CM         = 400
```

#### Line-by-Line Breakdown
* `""" ... """`: **Multi-line docstring (`PC 2.5`)**. Python treats triple-quoted strings at the top of a file or function as official documentation.
* `# ...`: **Single-line inline comment (`PC 2.5`)**. Everything after `#` is ignored by the Python interpreter.
* `BATTERY_CAPACITY_MAH = 2200`:
  * `BATTERY_CAPACITY_MAH` (**Constant identifier, `PC 2.1, 2.3`**): Python does not have a `const` keyword, so programmers write global constants in `UPPER_SNAKE_CASE` to signal they must never be modified while running.
  * `2200` (**Integer data type, `PC 2.2`**): A whole number representing battery capacity in milliamp-hours (`mAh`).
* `MIN_SAFE_VOLTAGE = 3.3`: **Floating-point data type (`float`, `PC 2.2`)** storing a decimal voltage value.

> [!tip] Further Reading
> * [Python Docs: Informal Introduction to Python (Numbers & Strings)](https://docs.python.org/3/tutorial/introduction.html)
> * [PEP 8 Style Guide: Constants & Comments](https://peps.python.org/pep-0008/#constants)

---

### Step 3: Write the Battery Runtime Function (`PC 2.2, 2.3, 2.4`)

Write a function named `calculate_runtime_hours(motor_load_ma)` that calculates how many hours the rover can drive under a given motor load, using the `math.floor()` library function (`PC 2.4`) and local variables (`PC 2.3`):

```python
# Calculates estimated rover runtime in whole hours (PC 2.2, 2.3, 2.4)
def calculate_runtime_hours(motor_load_ma):
    # Local variables exist only inside this function (PC 2.3)
    total_draw_ma = IDLE_CURRENT_MA + motor_load_ma
    raw_hours = BATTERY_CAPACITY_MAH / total_draw_ma
    safe_hours = math.floor(raw_hours)  # Standard library function (PC 2.4)
    return safe_hours
```

#### Line-by-Line Breakdown
* `def calculate_runtime_hours(motor_load_ma):`:
  * `def`: Keyword that defines a reusable Python function.
  * `(motor_load_ma)`: Parameter receiving the motor current draw passed in by the caller.
  * `:`: Colon marking the start of an indented code block (**4 spaces** is mandatory in Python syntax, `PC 2.1`).
* `total_draw_ma = IDLE_CURRENT_MA + motor_load_ma`: Creates a **local variable (`PC 2.3`)** combining the global constant `IDLE_CURRENT_MA` with the local parameter using addition (`+`, `PC 2.2`).
* `raw_hours = BATTERY_CAPACITY_MAH / total_draw_ma`: Uses floating-point division (`/`, `PC 2.2`) to compute exact hours.
* `safe_hours = math.floor(raw_hours)`: Calls `math.floor()` from Python's built-in `math` library (`PC 2.4`) to round down to the nearest whole safe hour.
* `return safe_hours`: Sends the calculated integer back to whichever line called the function.

> [!tip] Further Reading
> * [Python Docs: Defining Functions (`def`)](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
> * [Python Docs: `math.floor()` Standard Library Function](https://docs.python.org/3/library/math.html#math.floor)

---

### Step 4: Write the Sensor Distance Classifier (`PC 2.2, 3.1`)

Write a function named `classify_obstacle_zone(distance_cm)` using `if / elif / else` **selection constructs (`PC 3.1`)** to classify ultrasonic sensor readings into rover navigation zones:

```python
# Selection construct classifying ultrasonic distance readings (PC 3.1)
def classify_obstacle_zone(distance_cm):
    if distance_cm < 0 or distance_cm > MAX_RANGE_CM:
        return "SENSOR OUT OF RANGE"
    elif distance_cm < 20:
        return "CRITICAL STOP (< 20 cm)"
    elif distance_cm < 80:
        return "SLOW CAUTION (20 - 79 cm)"
    else:
        return "CLEAR PATH (80+ cm)"
```

#### Line-by-Line Breakdown
* `if distance_cm < 0 or distance_cm > MAX_RANGE_CM:`: Starts a conditional **selection construct (`PC 3.1`)** checking if the reading is outside valid physical bounds (`0` to `400 cm`) using comparison operators (`<`, `>`, `PC 2.2`).
* `elif distance_cm < 20:`: Short for *else if*—checked only when the first `if` condition was `False`.
* `else:`: Catch-all branch executed when the distance is between `80` and `400 cm`.

> [!tip] Further Reading
> * [Python Docs: `if`, `elif`, and `else` Statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements)

---

### Step 5: Write a Visual Battery Bar Helper (`PC 2.4, 3.1`)

Write a function named `draw_battery_bar(voltage)` that uses a `for` **iteration loop (`PC 3.1`)** and the built-in `round()` function (`PC 2.4`) to generate a 10-block battery charge bar:

```python
# Iteration construct building a 10-segment battery bar (PC 2.4, 3.1)
def draw_battery_bar(voltage):
    # Clamp voltage between 3.3V (0%) and 4.2V (100%)
    percent = (voltage - MIN_SAFE_VOLTAGE) / (4.2 - MIN_SAFE_VOLTAGE)
    blocks = round(percent * 10)  # Built-in library function (PC 2.4)

    bar = "["
    for i in range(10):           # Iteration construct (PC 3.1)
        if i < blocks:
            bar += "#"
        else:
            bar += "-"
    bar += "]"
    return bar
```

#### Line-by-Line Breakdown
* `blocks = round(percent * 10)`: Uses Python's built-in `round()` function (`PC 2.4`) to turn a decimal proportion into an integer between `0` and `10`.
* `for i in range(10):`: Starts a counted **iteration loop (`PC 3.1`)** that repeats exactly 10 times (`i = 0, 1, 2, ..., 9`).
* `bar += "#"`: Appends `#` for charged segments and `-` for empty segments, returning a string like `[#######---]`.

> [!tip] Further Reading
> * [Python Docs: `for` Statements & `range()`](https://docs.python.org/3/tutorial/controlflow.html#for-statements)
> * [Python Docs: Built-in `round()` Function](https://docs.python.org/3/library/functions.html#round)

---

### Step 6: Build the Main Control Loop (`PC 3.1, 4.1`)

Combine **sequence, selection, and iteration (`PC 4.1`)** inside a `main()` function using a `while` loop that runs until the user selects `"0"` to exit:

```python
# Main program algorithm combining sequence, selection, and iteration (PC 4.1)
def main():
    display_banner()
    choice = ""

    while choice != "0":
        choice = get_menu_choice()

        if choice == "1":
            load_input = int(input("Enter motor current draw in mA (e.g. 400): "))
            volt_input = float(input("Enter current LiPo voltage (3.3 - 4.2): "))

            hours = calculate_runtime_hours(load_input)
            bar   = draw_battery_bar(volt_input)

            print(f"Estimated Safe Runtime: {hours} hour(s)")
            print(f"Battery Charge Gauge:   {bar}")

        elif choice == "2":
            dist_input = int(input("Enter ultrasonic sensor distance in cm: "))
            zone = classify_obstacle_zone(dist_input)
            print(f"Navigation Status: {zone}")

        elif choice != "0":
            print("Invalid selection. Please enter 0, 1, or 2.")

    print("Simulator closed. Ready for Stage 2 hardware!")

# Run main() when script is executed directly
if __name__ == "__main__":
    main()
```

#### Line-by-Line Breakdown
* `while choice != "0":`: **Conditional iteration loop (`PC 3.1`)**—keeps displaying the menu repeatedly as long as `choice` is not equal (`!=`) to `"0"`.
* `int(input(...))` & `float(input(...))`: Converts text typed by the user (`str`) into an integer (`int`) or decimal (`float`) so arithmetic operators can be used (`PC 2.2`).
* `print(f"Estimated Safe Runtime: {hours} hour(s)")`: **Formatted string literal (f-string)**—inserts variable values directly inside `{}` curly braces.

> [!tip] Further Reading
> * [Python Docs: `while` Loop](https://docs.python.org/3/reference/compound_stmts.html#the-while-statement)
> * [Python Docs: Formatted String Literals (`f-strings`)](https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals)

---

### Step 7: Run, Test & Push to Git

1. Run `python3 telemetry_calc.py` in your VS Code terminal and test both menu options with multiple numbers.
2. Stage, commit, and push your completed `stage1_python/telemetry_calc.py` file to your Git repository (`git add`, `git commit`, `git push`).

---

## Part 2: Technical Explanation

### 1. Why Start with Pure Python Before Microcontroller Hardware?

In **Stage 1**, you learn core algorithmic building blocks—variables, scope, data types, `if/elif/else` decisions, `for`/`while` loops, and functions—without hardware wiring or display refresh delays getting in the way. **CircuitPython** (which we use in Stage 2 on the **Adafruit Feather RP2040 RFM95**) is built on the exact same Python 3 syntax, meaning every `def`, `if`, `for`, and `while` pattern you master here transfers directly onto the robot microcontroller.

### 2. Variable Scope & Constants (`PC 2.3`)

* **Global Scope (`BATTERY_CAPACITY_MAH`):** Declared at the top level of the file outside all functions. Any function can read it, making it ideal for fixed hardware specifications.
* **Local Scope (`total_draw_ma`, `bar`):** Created inside a function when it is called and automatically deleted from memory once `return` finishes. Keeping variables local prevents functions from accidentally interfering with one another.

### 3. Algorithm Flow (`PC 3.1, 4.1`)

```mermaid
flowchart TD
    A["Start main()"] --> B["Sequence: display_banner()"]
    B --> C{"Iteration: while choice != '0'"}
    C -- "True" --> D["Sequence: choice = get_menu_choice()"]
    D --> E{"Selection: choice == ?"}
    E -- "'1' (Battery)" --> F["Read mA & V -> Call runtime & bar functions"]
    E -- "'2' (Distance)" --> G["Read cm -> Call classify_obstacle_zone()"]
    E -- "'0' (Exit)" --> C
    E -- "Other" --> H["Print Invalid Warning"]
    F --> C
    G --> C
    H --> C
    C -- "False" --> I["Print Exit Message & End"]
```