---
date: 2024-06-09
isCurrent: false
softwareVersion: Godot 4.3
needsUpdating: false
publish: false
---

Every FPS needs an enemy!

# Create a Scene

Create a new scene (`Scene`→ `New Scene`) and create the root node as a `CharacterBody3D`. This will be the root node of the enemy object.

![[enemyNewRoot.png]]
![[enemyCharacterBody3d.png]]

Rename the node as `Enemy`.

![[enemyRename.png]]

Add a `MeshInstance3D` as a child of `Enemy`.

![[enemyAddMeshInstance3D.png]]

Click on the down arrow next to Mesh and choose New CapsuleMesh.

> [!note] This can be created as whatever type of object you wish, or a custom Mesh.

![[enemyNewCapsule.png]]

Ensure that the capsule is *vertical*. This simulates the character's body, so needs to stand upright. If the capsule is not vertical, change the rotate values to make it look like this.

![[enemyVerticalCapsule.png]]

# Timer

Add a `Timer` node as a child of enemy.
![[enemyNewTimer.png]]

With the Timer selected, set the wait time to something appropriate and set it to Autostart.

In this case, the enemy will wait 2 seconds before starting to move towards the player.

![[enemyTimerSettings.png]]


# Collision Shape

The last step is to create a Collision Shape (hitbox) for it to interact with other objects in the game.

Create a `CollisionShape3D` child node of Enemy.

![[enemyCollisionShape3D.png]]

With the CollisionShape3D selected, set the Shape attribute to a Capsule.

> [!note] If you set the MeshInstance3D to be any other shape than a capsule, you may need to modify this step to match.

![[enemyCollsionShape.png]]

# Navigation Agent
The next node to add is `NavigationAgent3D`. This is the node that will interact with the NavigationMesh created in another stage.

![[enemyNavAgent.png]]
# Script

Attach a new Script to the enemy node.

![[enemyAttachScript.png]]

Replace the script with the following code.

![[enemyScript.png]]

```gdscript
extends CharacterBody3D

@onready var nav_agent = $NavigationAgent3D
var SPEED = 3.0
var root_node

func _ready():
	root_node = get_parent()

func update_target_location (target_location):
	nav_agent.set_target_position(target_location)

func _physics_process(delta):
	var current_location = global_transform.origin
	var next_location = nav_agent.get_next_path_position()
	
	var player_pos = root_node.get_node("Player").global_position
	look_at(player_pos) # Enemy will turn to face player
	
	# Vector Maths
	var new_velocity = (player_pos-current_location).normalized() * SPEED

	velocity = new_velocity
	
	move_and_slide()
	
```

# Add Enemy Group

With the main enemy node selected, change to the **Node** tab. Click the plus button, and set the Global option to on. Name the group to `enemy`. 

> [!important] Note the capitalisation of **enemy**.

![[enemyGroup.png]]


# Save The Scene

Save the scene as `enemy.tscn`. 

![[enemySaveScene.png]]


![[commonBlocks#Commit & Push]]