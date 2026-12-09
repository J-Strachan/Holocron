---
isCurrent: true
needsUpdating: true
competency:
  - ICTPRG302
---
### The Program Development Cycle

The process of designing a program can be summarized in the following two steps:
1. Understand the task that the program is to perform
2. Determine the steps that must be taken to perform the task


```mermaid
flowchart LR
	A[Designing the program] --> B[Write the code] 
	B --> C[Correct syntax errors] 
	C --> D[Test the executable code]
	D --> E[Debug the code] --> A
```

#### Understanding the task

To understand the task that your program is trying to perform you need to find the problem that is being solved. In the real world as a professional software developer this would involve meeting with a **client** and interviewing them to figure out what the program is supposed to do.
- **Client:** A term we use to describe the person, group, or organization that is asking you to write a program. Could be a customer in the traditional sense, meaning someone who is paying you to write a program. It could be your boss, or the manager of a department within your company. Within the simulated work environment that is Riker's Beard the Client is your manager (your teacher, Ryan or Jacob)

#### Determining the steps

To better understand how to break down a task into steps we are going to look at 1 very basic non-programming example and 1 slightly more complex example that is very common in the IT world. We will look at a pair of situations that would require you as a programmer to create an **algorithm** to perform some simple tasks.
- **Algorithm:** A set of well-defined logical steps that must be taken to perform a task. Note that each step in an algorithm are sequentially ordered. Step 1 must be performed before step 2.

<div style="display: flex; gap: 20px;"> 
	<div style="flex: 1;"> 
		<h3>You are teaching someone a cooking recipe that requires them to boil water. They have no idea how. Write an algorithm that they can follow to boil water</h3> 
		<p>1. Pour the desired amount of water into a pot</p> 
		<p>2. Put the pot on a stove burner</p>
		<p>3. Turn the burner to high</p>
		<p>4. Watch the water until you see large bubbles rapidly rising. When this happens, the water is boiling.</p>
	</div> 
	<div style="flex: 1;"> 
		<h3>You are asked by your client to write a program to calculate and display the gross pay for an hourly paid employee</h3> 
		<p>1. Get the number of hours worked</p> 
		<p>2. Get the hourly pay rate</p>
		<p>3. Multiply the number of hours worked by the hourly pay rate</p>
		<p>4. Display the result of the calculation that was performed in Step 3</p>
	</div> 
</div>

We have written these algorithms so that they are simple sequential steps that can be easily understood. However if we put these instructions into a computer it won't understand. These steps needs need to be translated into code. Programmers commonly use two tools to help them accomplish this: **psuedocode** and **flowcharts**.
- **Psuedocode:** The word 'psuedo' means fake, so psuedocode is fake code. It is an informal language that has no rules and is not meant to be compiled or executed by a computer. Psuedocode is used my programmers to plan out what each line of code should do in theory.
- **Flowcharts:** In programming flowcharts are used to graphically depicts the steps that an algorithm will take. The shapes that are used in a programming flowchart have their own meaning:
	- **Oval shapes:** These are called *terminal symbols* and represent the start and end points of a program
		```mermaid
		flowchart LR
			start([start])
		```
	- **Parallelograms:** These are called *input symbols* and *output symbols*. What information is the user giving the program and what information is the program outputting to the user. 
		- If it is leaning to the right is in an input.
		- If it is leaning to the left it is an output.
		```mermaid
		flowchart LR
			input[/input/]
			output[\output\]
		```
	- **Rectangles:** These are called *processing symbols* and are used whenever the program is processing any information or making a calculation.
		```mermaid
		flowchart LR
			process[process]
		```


	<div style="display: flex; gap: 20px;"> 
		<div style="flex: 1;"> 
			<h3>Boiling water psuedocode</h3> 
			<p>Display "How much water will be boiled?"</p> 
			<p>Input amount of water</p>
			<p>Place amount of water into pot</p>
			<p>Place pot onto burner and set burner to high</p>
			<p>Wait for water to boil</p>
			<p>Check if the water is boiled yet</p>
		</div> 
		<div style="flex: 1;"> 
			<h3>Payroll psuedocode</h3> 
			<p>Display "Enter the number of hours the employee worked"</p> 
			<p>Input hours</p>
			<p>Display "Enter the employee's hourly pay rate"</p>
			<p>Input payRate</p>
			<p>Set grossPay = hours * payRate</p>
			<p>Display "The employee's gross pay is $" + grossPay</p>
		</div> 
	</div>


```mermaid
flowchart TD
	subgraph Chart1["Boiling water flowchart"]
		direction TD
			1A([Start]) --> 1B[\How much water will be boiled?\]
			1B --> 1C[/Amount of water/]
			1C --> 1D[Place amount of water into pot]
			1D --> 1E[Place pot onto burner and set burner to high]
			1E --> 1F[Wait for water to boil]
			1F --> 1G{Is water boiled}
			1G -- No --> 1F
			1G -- Yes --> 1H([End])
		end
	
	subgraph Chart2["Payroll flowchart"]
		direction TD
			2A([Start]) --> 2B[\Enter the number of hours the employee worked\]
			2B --> 2C[/hours/]
			2C --> 2D[\Enter the employee's horly pay rate\]
			2D --> 2E[/payRate/]
			2E --> 2F[grossPay = hours * payRate]
			2F --> 2G[\The employee's gross pay is $grossPay\]
			2G --> 2H([End])
		end
```

When it comes time to designing your own programs. These tools will assist you in understanding what exactly you are making before you start coding. This will improve efficiency and ensure that you don't make common errors when creating your programs. These tools also provide evidence that your work is your own and will be relevant to assessment going forward.