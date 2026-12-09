### Variables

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
```python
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
### Functions
### Classes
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


### Decisions
### Sequences
### Loops