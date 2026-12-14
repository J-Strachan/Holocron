---
theme: simple
highlightTheme: zenburn
isCurrent: true
needsUpdating: true
competency:
  - ICTPRG302
css: css/holocronSlides.css
---

# Programming Fundamentals

### Competency: ICTICT213
---

## Variables

Most programming languages require that you **declare** all of the variables that you intend to use in a program.

- **Variable Declaration:** A statement that specifies the kind of variable, its name, and its value.
    
- Contains **4 main components** _(though 1 or more may be missing depending on the language/situation)_.
    

--

### Components of a Variable Declaration

```mermaid
flowchart LR
	A[1. Data Type] --> B[2. Variable Name]
	B --> C[3. Assignment Operator =]
	C --> D[4. Variable Value]
```

**Example (Payroll Calculator):**

```psuedocode
int payRate = 18.75
```

- `int` — Variable data type
    
- `payRate` — Variable name
    
- `=` — Assignment operator
    
- `18.75` — Value of the variable
    

--

### Common Data Types

- **`int` (Integer):** Whole numbers without decimals, including negative numbers and zero (e.g., `42`, `-7`).
    
- **`float` (Floating-Point):** Numbers with fractional or decimal parts (e.g., `18.75`, `3.14`).
    
- **`bool` (Boolean):** Logical values with only two states: `true` or `false`.
    
- **`char` (Character):** A single letter, digit, punctuation mark, or symbol (e.g., `'A'`, `'?'`).
    
- **`str` (String):** A sequence of characters used to represent text (e.g., `"Hello"`).
    

---
## Operators

Throughout your program, you will make changes to the value of variables using mathematical operators.

```mermaid
flowchart LR
	A[Variable Name] --> B[Operator Symbol]
	B --> C[Value Changed By/To]
```

> [!warning] The rules of the original variable type still apply—breaking them will cause an error!

--

### Assignment Operator

**Reassigning a completely new value (`=`):**

```psuedocode
payRate = 24
```

> "The pay rate is now equal to 24"

--
### Addition & Subtraction

**Increasing a variable (`+=`):**

```psuedocode
payRate += 2
```

> [!hint]-
>This is exactly the same as stating the "THE PAY RATE IS NOW EQUAL TO ITSELF PLUS 2"
>This would have the same output as
>```psuedocode
>payRate = payRate + 2
>```

**Decreasing a variable (`-=`):**

```psuedocode
payRate -= 5
```

--

> [!question] Quick Check What would `payRate` be equal to after running 
> ```psuedocode
> payRate = 24
> ```
> ```psuedocode
> payRate += 2
> ```
> ```psuedocode
> payRate -= 5
> ``` 

--

###  Multiplication & Division

- **`*`** Multiplication
- **`/`** Division 
	- In Python, dividing integers automatically converts the variable to a `float` to allow decimals
	- In other languages this is not the case. Errors may occur when Dividing an `int`


---
## Functions

A **function** is a prewritten **module** (group of statements) designed to perform a specific task when called.

```mermaid
flowchart LR
	A[Declaration Keyword e.g. def] --> B[Function Name]
	C[Return Data Type e.g. void] -->B
	B --> D["Parameters (in parentheses)"]
```

- **Parameters:** Required inputs for a function. Parentheses `()` are always required, even if empty.

--
### Function structure examples
In python:

```python
def payRoll(hours, payRate):
```

In c based languages:

```cpp
void payroll(hours, payRate){
}
```



--

### Function Example: Payroll

**Defining the function:**

```python
def payRoll(hours, payRate):
	float grossPay = hours * payRate
	Display "The employee's gross pay is $" + grossPay
```

**Calling the function:**

```
payRoll(35, 19.55)
```

_Passes `35` as `hours` and `19.55` as `payRate`._

--

### Local vs. Non-Local Variables

> [!important] Scope Matters! **Local Variable:** Created inside a function (including parameters) and can **only** be accessed within that function.

**Spot the 5 variables below. Which are local?**

```python
float salary = 19.55
str message = "The employee's gross pay is $"

def payRoll(hours, payRate):
	Global message
	float grossPay = hours * payRate
	print(message + grossPay)

payRoll(35, salary)
```

note:
- **Local:** `hours`, `payRate`, `grossPay`
- **Non-Local (Global):** `salary`, `message`

--

### Why Use Modularisation?

1. **Simpler Code**
    
    - Several small modules are much easier to read than one giant sequence of statements.
        
2. **Code Reuse**
    
    - Write a function once and call it multiple times to avoid duplicating code.
        
3. **Better Testing and Editing**
    
    - Test modules individually and fix bugs in one place rather than hunting through the whole program.
        

---
## Classes

A **class** specifies the variables and functions for a particular type of object—acting like a **blueprint**.

- A blueprint isn't a house, but it describes what a house has (rooms, paint colour) and does.
    
- You can build thousands of houses from one blueprint.
    

![[houseClassExample1.png]]

--

### Creating a Class & Object

**1. Define the Class (Blueprint):**

```
class House:
	int windows
	int doors
	int rooms
	bool hasGarage
	bool hasSwimPool
	bool hasStatues
	bool hasGarden
```

**2. Instantiate the Object:**

```
new House(4, 2, 4, true, false, false, false)
```

![[houseClassExample2.png]]

---
## Algorithm Design: Sequence

If a set of instructions is executed in the exact order they appear (top to bottom), it is a **sequence**.

![[structuresSequenceDecisionLoop.jpeg|450]]

--

### Sequence in Everyday Life

Each step must finish before the next begins:

1. Get out of bed
    
2. Shower
    
3. Get dressed
    
4. Eat breakfast
    
5. Brush teeth
    
6. Leave house
    

![[sequenceRecipe.jpeg|350]]

--

### Sequence Flowchart: Making Hummus

```mermaid
flowchart TD
	A[Place all ingredients in food processor] --> B[Cover and process until pureed]
	B --> C[Serve with pita chips, warm pitas, or veggies]
	C --> D[Store remaining hummus in fridge for up to 10 days]
```

---
## Algorithm Design: Decisions

**Decisions** (or _selection_) allow a program to take different paths depending on whether a **condition** is true or false.

![[structuresSequenceDecisionLoop.jpeg|450]]

--

### Decision Structures

#### `IF...THEN`

```psuedocode
IF <condition>
THEN
    <THEN block statements>
```

_Executes the block only if the condition is true._

#### `IF...THEN...ELSE`

```psuedocode
IF <condition>
THEN
    <THEN block statements>
ELSE
    <ELSE block statements>
```

_Provides an alternative path if the condition is false._

> **Example Condition:** `IF time > 3:30pm THEN go home`

--

### Example 1: Temperature Alert

**Task:** Display temperature in **Red** if above $30^\circ\text{C}$, and **Blue** if below $30^\circ\text{C}$.

|   |   |
|---|---|
|**Temperature**|**Output Colour**|
|$> 30$|Red|
|$< 30$|Blue|

```mermaid
flowchart TD
	Start([Start]) --> Input[/Get temp from sensor/]
	Input --> Q1{Temp > 30?}
	Q1 -->|Yes| Red[/Display in RED/]
	Q1 -->|No| Blue[/Display in BLUE/]
	Red --> End([End])
	Blue --> End
```

--

### Example 2: Exam Grades

|   |   |
|---|---|
|**Score**|**Grade**|
|$> 90$|A|
|$75 - 89$|B|
|$55 - 74$|C|
|$45 - 54$|D|
|$\le 44$|E|

--

```mermaid
flowchart TD
	Start([Start]) --> Input[/Get Student Score/]
	Input --> C1{Score > 90}
	C1 -->|Yes| G1[/Grade = A/]
	C1 -->|No| C2{Score >= 75}
	C2 -->|Yes| G2[/Grade = B/]
	C2 -->|No| C3{Score >= 55}
	C3 -->|Yes| G3[/Grade = C/]
	C3 -->|No| C4{Score >= 45}
	C4 -->|Yes| G4[/Grade = D/]
	C4 -->|No| G5[/Grade = E/]
```

---
## Algorithm Design: Loops

**Loops** allow a block of code to repeat multiple times—saving you from writing repetitive code.

- Computers excel at repetition without making human errors.
- Like decisions, loops rely heavily on **conditions**.
- Watch: [Loops Video](https://youtu.be/2e0HmKTSq2k "null")
- Reference: ![[Presentation-Loops.pdf]]
    

![[structuresSequenceDecisionLoop.jpeg|387]]

--

### While vs. Do...While Loops

#### While Loop

Condition is at the **top**. May run **0 or more** times.

```mermaid
flowchart TD
	S([Start]) --> B[Put Bread in Toaster]
	B --> Q{Toast Ready?}
	Q -->|No| W[Watch Toaster]
	W --> Q
	Q -->|Yes| E[Eat Toast]
	E --> End([End])
```
--
#### Do...While Loop

Condition is at the **bottom**. Always runs **at least once**.

```mermaid
flowchart TD
	S([Start]) --> B[Put Bread in Toaster]
	B --> W[Watch Toaster]
	W --> Q{Toast Ready?}
	Q -->|No| W
	Q -->|Yes| E[Eat Toast]
	E --> End([End])
```

--

### For Loop

A structured loop using a **Loop Control Variable** to determine exactly how many times the loop runs.

```mermaid
flowchart LR
	S([Start]) --> Init[1. Init Control Variable]
	Init --> Cond{2. End Condition Met?}
	Cond -->|Yes| End([End])
	Cond -->|No| Body[3. Body of Loop]
	Body --> Upd[4. Update Variable]
	Upd --> Cond
```