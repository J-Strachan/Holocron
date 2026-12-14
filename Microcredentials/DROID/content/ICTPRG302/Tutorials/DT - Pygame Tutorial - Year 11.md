---
theme: simple
highlightTheme: zenburn
isCurrent: true
needsUpdating: true
competency:
  - ICTPRG302
css: css/holocronSlides.css
---

# Building Your First Game

### Applying Programming Fundamentals with Python & Pygame
---

## From Theory to Practice

You've just learned the core building blocks of programming. Today, we are going to use **all of them** to build an interactive game window with a moving player!

- **Variables & Data Types** $\rightarrow$ Screen size & game states
    
- **Classes & Objects** $\rightarrow$ Creating our player rectangle
    
- **Loops (`while` & `for`)** $\rightarrow$ Keeping the game running frame-by-frame
    
- **Functions** $\rightarrow$ Organising drawing and movement logic
    
- **Decisions (`if`)** $\rightarrow$ Responding to keyboard presses
    

--

### What We Are Building

By the end of this tutorial, you will have a working Python program where:

1. A $1200 \times 800$ black game window opens.
    
2. A red square (our player) appears on screen.
    
3. Pressing **W, A, S, D** moves the player smoothly around the window.
    
4. Clicking the window's **X** button cleanly closes the game.
    

> [!tip] Setup Check Make sure you have a blank file named `main.py` open in your code editor and `pygame` installed (`pip install pygame`).

---
## Step 1: Sequence & Variables

Remember **Sequence**: computers execute instructions from top to bottom. First, we must import Pygame, turn it on, and set up our window dimensions using **Variables**.

```python
import pygame

# 1. Initialise Pygame and set up window
pygame.init()
screen_width = 1200
screen_height = 800

screen = pygame.display.set_mode((screen_width, screen_height))
```

--

### Theory Connection: Variables

Notice how Python handles variable declarations slightly differently from pseudocode:

|   |   |   |
|---|---|---|
|**Theory Component**|**Pseudocode**|**Our Python Code**|
|**Data Type**|`int`|_(Inferred automatically!)_|
|**Variable Name**|`screenWidth`|`screen_width`|
|**Assignment**|`=`|`=`|
|**Value**|`1200`|`1200`|

> [!note] What is `screen`? `screen` is a variable storing our game window **Object** so we can draw things onto it later!

---
## Step 2: Classes & Objects

In your theory slides, a **Class** was compared to a house blueprint, and an **Object** was the actual house built from it.

Pygame has a built-in blueprint called `Rect` (Rectangle). Let's instantiate a `Rect` object for our player, and create a `bool` variable to control our game.

```python
# 2. Main game loop variables
player = pygame.Rect((300, 250, 10, 10))
running = True
```

--

### Anatomy of the `player` Object

```mermaid
flowchart LR
	A["pygame.Rect(...)"] --> B["X Position: 300"]
	A --> C["Y Position: 250"]
	A --> D["Width: 10px"]
	A --> E["Height: 10px"]
```

- **`player`** is an **Object** built from Pygame's `Rect` **Class**.
    
- Because it's a `Rect` object, it already knows how to store its own coordinates and comes with built-in functions (methods) like `.move_ip()`!
    
- **`running = True`** is a **Boolean (`bool`)** variable. As long as this stays `True`, our game stays alive.
    

---
## Step 3: The Core Game Loop

Games are just flipbooks—they draw a picture, erase it, move things slightly, and draw it again 60+ times a second. This requires a **`while` loop**.

```python
# 3. The core game loop
while running:
    # Handle window events (like clicking the 'X' button)
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
            
    # Refresh the display
    pygame.display.update()

pygame.quit()
```

--

### Loops & Decisions Working Together

Look closely at the indentation inside Step 3. We have **nested** structures here:

```mermaid
flowchart TD
	Start([Start]) --> While{"while running == True?"}
	While -->|Yes| For["for each event in Pygame events"]
	For --> If{"event.type == QUIT?"}
	If -->|Yes| Stop["running = False"]
	If -->|No| NextEvent[Check next event]
	Stop --> Update["pygame.display.update()"]
	NextEvent --> Update
	Update --> While
	While -->|No| Quit(["pygame.quit()"])
```

- **While Loop:** Runs continuously until `running` becomes `False`.
    
- **For Loop:** Checks every single mouse/window event that happened during that split second.
    
- **If Decision:** Checks if the user clicked the close button (`pygame.QUIT`).
    

---
## Step 4: Modularisation with Functions

Remember **why we use modularisation**: simpler code, code reuse, and easier debugging.

Instead of cramming all our drawing and movement code into the game loop, let's define two custom **Functions** near the top of our file (right after `screen = ...`).

```python
# --- DEFINE CUSTOM FUNCTIONS ---

def draw_player(surface, color, position):
    pygame.draw.rect(surface, color, position)
```

--

### Understanding `draw_player`

```mermaid
flowchart LR
	A["def"] --> B["draw_player"]
	B --> C["(surface, color, position)"]
```

- **`surface`**, **`color`**, and **`position`** are **Parameters** (Local Variables).
    
- They act as placeholders:
    
    - `surface`: _Where_ are we drawing? (Our `screen`)
        
    - `color`: _What colour_ using RGB values? `(255, 0, 0)` is pure Red!
        
    - `position`: _Which rectangle_ are we drawing? (Our `player` object)
        

---
## Step 5: Decisions & Input Logic

Now let's write our second custom function right below `draw_player`. This function will check which keys are currently being held down and move the player accordingly.

```python
def key_press(input):
    if input[pygame.K_w] == True:
        player.move_ip(0, -1)
    if input[pygame.K_a] == True:
        player.move_ip(-1, 0)
    if input[pygame.K_s] == True:
        player.move_ip(0, 1)
    if input[pygame.K_d] == True:
        player.move_ip(1, 0)
```

--

### How Screen Coordinates & `IF` Decisions Work

> [!question] Quick Check! Why does pressing **W** (Up) use `-1` for the Y-axis instead of `+1`?

- In computer graphics, `(0, 0)` is the **top-left** corner of the screen!
    
- **Moving Right (`D`):** Increases X $\rightarrow$ `(1, 0)`
    
- **Moving Left (`A`):** Decreases X $\rightarrow$ `(-1, 0)`
    
- **Moving Down (`S`):** Increases Y $\rightarrow$ `(0, 1)`
    
- **Moving Up (`W`):** Decreases Y $\rightarrow$ `(0, -1)`
    

> [!tip] Why four separate `if` statements? Using four separate `if` decisions instead of `if...elif...else` allows the player to hold **W and D** at the same time to move diagonally!

---
## Step 6: Putting It All Together

Defining a function doesn't run it—we have to **call** our functions inside our `while` loop! Update your `while running:` loop so it looks like this:

```python
# 3. The core game loop
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
    
    # Clear the screen from the previous frame
    screen.fill((0, 0, 0))

    # Get input states
    key_pressed = pygame.key.get_pressed()

    # --- CALL CUSTOM FUNCTIONS HERE ---
    draw_player(screen, (255, 0, 0), player)
    key_press(key_pressed)

    # Refresh the display
    pygame.display.update()

pygame.quit()
```

--

### Why `screen.fill((0, 0, 0))` Matters

Look at the **Sequence** inside our loop:

1. Fill the screen with black `(0, 0, 0)` to wipe away the previous frame.
    
2. Check what keys are pressed (`key_pressed`).
    
3. Call `draw_player(...)` to draw the red square in its current spot.
    
4. Call `key_press(...)` to update the square's coordinates for the next frame.
    
5. Update the display.
    

> [!warning] Bug Hunt! What happens if you delete `screen.fill((0, 0, 0))`? Try commenting it out with a `#` and running your game to see! _(Hint: Your player becomes a paintbrush!)_

---
## Complete Code Check

Compare your `main.py` against the full code below to check your indentation and spelling:

```python
import pygame

# 1. Initialise Pygame and set up window
pygame.init()
screen_width = 1200
screen_height = 800

screen = pygame.display.set_mode((screen_width, screen_height))

# --- DEFINE CUSTOM FUNCTIONS ---
def draw_player(surface, color, position):
    pygame.draw.rect(surface, color, position)

def key_press(input):
    if input[pygame.K_w] == True:
        player.move_ip(0, -1)
    if input[pygame.K_a] == True:
        player.move_ip(-1, 0)
    if input[pygame.K_s] == True:
        player.move_ip(0, 1)
    if input[pygame.K_d] == True:
        player.move_ip(1, 0)

# 2. Main game loop variables
player = pygame.Rect((300, 250, 10, 10))
running = True

# 3. The core game loop
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
    
    screen.fill((0, 0, 0))
    key_pressed = pygame.key.get_pressed()

    draw_player(screen, (255, 0, 0), player)
    key_press(key_pressed)

    pygame.display.update()

pygame.quit()
```

---
## Extension Challenges

Finished early? Apply your programming fundamentals to upgrade your game:

1. **Variables & Data Types:** Create a variable called `speed = 2` (or `5`) and replace the `1` and `-1` values in `key_press()` so you can easily control how fast the player moves.
    
2. **RGB Colours:** Change the player's colour from red `(255, 0, 0)` to green, blue, or yellow, and change the background `screen.fill()` colour.
    
3. **Decisions (`if`):** Add boundary checking inside `key_press()` so the player cannot walk off the edges of the $1200 \times 800$ screen! _(Hint: check `player.x` and `player.y`)_
    
4. **Objects & Functions:** Instantiate a second `pygame.Rect` object called `enemy` and reuse your `draw_player()` function to draw it on screen in a different colour!