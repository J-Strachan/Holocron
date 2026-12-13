---
isCurrent: true
needsUpdating: true
competency:
  - ICTICT213
---
## Variables

Most programming languages require that you **declare** all of the variables that you intend to use in a program
- **Variable Declaration:** A statement that typically specifies the kind of variable that is being declared, the variables name, and the value of the variable. In most situations the variable declaration contains 4 important components (however there are times and situations where 1 or more pieces will be missing but it's situational)
```mermaid
flowchart TD
	A[The variable data type]
	B[The variable's name]
	C[The assignment operator =]
	D[The variables value]
```
For example if we were creating the payroll calculator from the last lesson and wanted to introduce a variable for the base payRate we could use the statement
```cpp
int payRate = 18.75
```
In this example:
- **int** is the variable data type
- **payrate** is the name of the variable
- the assignment operator is **=** in most programming languages
- **18.75** is the value of the variable

There are a variety of variable data types that you will use in programming. Most commonly you will use
- **int:** Integer variables store a whole number without decimals, including negative numbers and zero
- **float:** Floating-Point variables store numbers with fractional or decimal parts
- **bool:** Boolean variables store logical values with only two possible states: **true** or **false**
- **char:** Character variables store a single letter, digit, punctuation mark, or symbol
- **str:** String variables store a sequence of characters used to represent text
#### Operators
Throughout your program you will make changes to the value of variables. We use basic mathematical operators to do so but they are occasionally different in programming. 
To use an operator to change a variable value you use the following sequence of code

```mermaid
flowchart TD
	A[The variable's name]
	B[The relevant operator symbol]
	C[The value the variable is being changed by/to]
```

Here are some basic examples of commonly used operators in programming. For all of these the rules of the original variable type would apply and you would get an error if you broke those rules.

If we wanted to completely change the value of a variable to something entirely new we would reuse the **=** symbol.
```python
payRate = 24
```
> [!hint]-
> Think of this statement as "THE PAY RATE NOW EQUALS 24" 

If we wanted to increase the variable by an amount we would use the **+=** symbol
```python
payRate += 2
```
 > [!hint]-
>This is exactly the same as stating the "THE PAY RATE NOW EQUALS ITSELF PLUS 2"
>This would have the same output as
>```python
>payRate = payRate + 2
>```

The same is true for the **-=** symbol
```python
payRate -= 5
```
> [!Question]
> What would payRate now be equal to after these three operator statments?

The last 2 basic mathematical operators are:
- <strong>*</strong> is the symbol for multiplication
- **/** is the symbol for division
> [!Warning]
> In some coding languages using certain operators will change the variable type. For example if you use division on an integer in Python, variable type will change to a float to allow for potential decimal points.
## Functions
A function is a type of **module** that is are prewritten to perform a specific task and can be called within a program to perform that task.
- **Module:** A group of statements that exist within code
In most coding languages functions do not run on their own but instead are defined in one section of the code and then called in another section when they are needed to be used.
Functions are declared 3 main components:
```mermaid
flowchart TD
	A[Function declaration keyword -in python this is def-]
	B[The name of the function]
	C[The parameters of the function if any and contained in parentheses]
```
- **Parameters:** The required input for a function. If a function uses variables that are declared outside the function then they must be included in the parameters. Even if the function has no parameters then the parentheses ( ) are still required.

As an example we will create a function for the payroll psuedocode that we looked at last week
```
def payRoll(hours, payRate):
	float grossPay = hours * payRate
	Display "The employee's gross pay is $" + grossPay
```

The above function **payRoll** has the simple purpose of calculating the gross pay of an employee when given the hours they worked and the **payRate** of the employee and the function receives the parameters of hours and payRate when called.

Calling a function is going to be different depending on the language you are programming in but it will generally involve stating the functions name and providing the parameters. To continue with our example
```
payRoll(35, 19.55)
```
In this example I have provided **35** as the number of **hours** and **19.55** as the **payRate** so the function will complete its task with those variables.

> [!Important]
> Notice in the def payRoll code that the **grossPay** variable was fully declared within the function. That means that each time this function is called it will create a new variable called grossPay to be used once and then not used again. It is very important to keep track of which variables in your program are **local** and which variables are not **local**
> - **Local Variable:** A variable created inside a function (including function parameters) that can only be accessed within that function.
> 
> > [!Quiz]-
> > In the following script there are 5 variables. Which variables are **local** and which ones are not **local**?
> > ```
> > float salary = 19.55
> > str message = "The employee's gross pay is $"
>  >def payRoll(hours, payRate):
>  >	float grossPay = hours * payRate
>  >	Display message + payRate
>  >payRoll(35, salary)
> > ```

#### Why use functions? What is Modularisation?
##### Simpler Code
A program's code tends to be simpler and easier to understand when it is broken down into modules. Several small modules are much easier to read than one long sequence of statements
##### Code Reuse
Modules also reduce the duplication of code within a program. If a specific operation or sequence of actions is performed multiple times in a program we can instead write a function that completes that operation and then just use the function multiple times.
##### Better Testing and Editing
When each task within a program is contained in its own module, testing and debugging becomes simpler. Programmers can test each module/function individually to determine whether it is correctly working. Furthermore when fixing errors in an operation that you do multiple times in a program you only need to fix 1 error rather than searching your program for each time it is used.

## Classes
A class is code that specified the variables and functions for a particular type of object. Think of a class like a "blueprint" for objects that will exist in your program. Like the blueprint for a house it serves a similar purpose. The blueprint is not a house, but it is a detailed description of a house and all the things a house needs to do. The blueprint will contain variables like number of rooms and paint colour. When we use the blueprint to build the actual house, we could say we are building the house described in the blueprints, we could make small adjustments to the blueprints, we could make a thousand identical houses from the same blueprint. 

![[houseClassExample1.png]]

When you create a class you tell the program what variables to include as a part of the object
```python
class House:
	int windows
	int doors
	int rooms
	bool hasGarage
	bool hasSwimPool
	bool hasStatues
	bool hasGarden
```
and when you create the object based on the class you inform what the variables will equal
```python
new House(4, 2, 4, true, false, false, false)
```
![[houseClassExample2.png]]

![[Theory#Algorithm Design - Sequence]]

![[Theory#Algorithm Design - Decisions]]

![[Theory#Algorithm Design - Loops]]