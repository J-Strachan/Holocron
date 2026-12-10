---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---
## Part 1: Essential Terminal Commands

Before writing a script, you need to know how to navigate the terminal. Open your terminal (`Ctrl + Alt + T` on Ubuntu/Raspberry Pi) and try these core commands:

- `pwd` (**P**rint **W**orking **D**irectory): Shows the exact folder you are currently inside.
- `ls` (**L**i**s**t): Displays all files and folders in your current location.
- `cd <folder>` (**C**hange **D**irectory): Moves you into a different folder (e.g., `cd Desktop`). Use `cd ..` to go back up one level.
- `mkdir <name>` (**M**a**k**e **Dir**ectory): Creates a new folder.
- `nano <filename>` : Opens a simple, beginner-friendly text editor directly inside the terminal.

### Managing Software with `apt`

Ubuntu and Raspberry Pi OS use a tool called **APT** (Advanced Package Tool) to download and install software from official repositories (like an app store for the terminal).
To install software, you need administrator privileges, which we get by putting `sudo` (**S**uper**U**ser **Do**) in front of our command:
1. `sudo apt update` — Refreshes the list of available software and updates. _(Always run this first!)_
2. `sudo apt upgrade -y` — Installs the newest versions of software already on your system. The `-y` flag automatically answers "Yes" to any confirmation prompts.
3. `sudo apt install <package_name> -y` — Downloads and installs a specific program.

## Part 2: Anatomy of a Bash Script 

Let's create a workspace for your scripts. Run these commands in your terminal:

```
mkdir ~/scripts
cd ~/scripts
nano hello.sh
```
![[bashPart2Step1.png]]
When you hit enter on the last line you should end up with a screen like this
![[bashPart2Step2.png]]
_(Note: Bash scripts traditionally end with `.sh`)_

Type the following code into the `nano` editor:
```
#!/bin/bash

# This is a comment. The computer ignores it!
# Comments help humans understand what the code does.

echo "Hello, Year 11!"
echo "Today's date is:"
date
```
![[bashPart2Step3.png]]
### How to Save and Exit `nano`:
1. Press `Ctrl + O` (Write Out) and hit `Enter` to save.
2. Press `Ctrl + X` to exit back to the terminal.
### Making Your Script Executable
By default, Linux treats new text files as harmless documents, not runnable programs. You must give your file **execute permissions** using the `chmod` (change mode) command:

```
chmod +x hello.sh
```

Now, run your script by typing `./` before the filename:

```
sudo ./hello.sh
```
![[bashPart2Step4.png]]

It is going to ask for you password. Just put it in and hit enter *there may not be and asterisks that show up when typing your password. It is working just type the full password and press enter*

![[bashPart2Step5.png]]
The terminal will output based on the script and the bash script will appear as a file in your devices home directory.
### Key Concepts Used Above:
- **The Shebang (`#!/bin/bash`):** This _must_ be the very first line of every Bash script. It tells the operating system to use the Bash interpreter to run the file.
- **Comments (`#`):** Anything after a `#` on a line is ignored by the computer. Always comment your code!
- **`echo`:** Prints text to the terminal screen (similar to `print()` in Python).

## Part 3: Variables and User Input

Scripts become much more powerful when they can store information and interact with the user.
- **Variables:** Store data without spaces around the `=` sign (e.g., `USER_NAME="Alex"`). To use the variable later, put a `$` in front of it (`$USER_NAME`).
- **User Input:** Use the `read` command to pause the script and wait for the user to type something.

Let's test this by creating a new script:

```
nano greeter.sh
```

Add this code:

```
#!/bin/bash

echo "What is your name?"
read STUDENT_NAME

echo "Welcome to Linux scripting, $STUDENT_NAME!"
```

Save (`Ctrl + O`, `Enter`), exit (`Ctrl + X`), make it executable (`chmod +x greeter.sh`), and run it (`./greeter.sh`).

If you have done this correctly your output should look like this (spell your name correctly when you do this)
![[bashPart3Step1.png]]

## Part 4.1: Building the Software Installer Script (`PC 2.5, 2.6')

Now it's time for the main project. You are going to write a script that updates a Linux system and installs the tools needed for your subject

Create a new file called `setup.sh`:

```
nano setup.sh
```

Type or paste the following script into the editor:

```
#!/bin/bash

# ==========================================
# Automated Student Workstation Setup Script
# ==========================================

echo "=========================================="
echo "   Starting Automated System Setup...     "
echo "=========================================="

# Step 1: Ask the user for confirmation before starting
echo "This script will update your system and install htop, git, and neofetch."
echo "Press [Enter] to continue, or [Ctrl + C] to cancel."
read

# Step 2: Update the package list
echo "[1/4] Updating package lists..."
sudo apt update

# Step 3: Upgrade existing packages
echo "[2/4] Upgrading installed software (this may take a minute)..."
sudo apt upgrade -y

# Step 4: Install our chosen software packages
echo "..."
sudo apt

# Step 5: Clean up unnecessary installation files
echo "[4/4] Cleaning up temporary files..."
sudo apt autoremove -y

echo "=========================================="
echo "   Setup Complete! Launching Neofetch...  "
echo "=========================================="

# Run neofetch to show off the updated system!
neofetch
```

> [!DANGER]
> Step 4 has been intentionally left blank. This section will depend on your subject
> DO NOT RUN **setup.sh** WITHOUT FILLING IN THIS SECTION CORRECTLY

## Part 4.2: Run Your Installer!

Save and exit `nano`, then make the script executable and run it:

```
chmod +x setup_pi.sh
./setup_pi.sh
```

## Quick Reference Cheat Sheet

|                             |                                                                 |
| --------------------------- | --------------------------------------------------------------- |
| **Command / Syntax**        | **Description**                                                 |
| `#!/bin/bash`               | Required first line of a Bash script.                           |
| `chmod +x file.sh`          | Gives a script permission to run. chmod is short of change mode |
| `./file.sh`                 | Executes a script in the current folder.                        |
| `sudo apt update`           | Refreshes the software catalog.                                 |
| `sudo apt install <app> -y` | Installs an app without asking for confirmation.                |
| `echo "Text"`               | Displays text in the terminal.                                  |
| `read VAR_NAME`             | Saves user keyboard input into a variable.                      |
| `$VAR_NAME`                 | Retrieves the value stored inside a variable.                   |
