The idea is that the player has a walk direction which is based on the direction he last walked in.

```
var look_direction = Vector2(1,0)

func _physics_process(delta):
	if is_on_floor():
		move.x = float((Input.get_action_raw_strength("right") - Input.get_action_raw_strength("left")) * 100)
	else:
		move.x = lerp(move.x, 0, JUMP_MODIFIER)
	# ...
	if move.x > 0:
		look_direction = Vector2(1,0)
	elif move.x < 0:
		look_direction = Vector2(-1,0)
	# ...
	if Input.is_action_just_pressed("throw"):
		throw()
```

To shoot in a direction facing up- or downwards I first tried to apply force to a just created objectile. This worked ok for upward shots but not downward but I didn't get behind the "why".

In my 2D scene the Player is always in the middle of the screen, so I can approximate the position.
The accurate pixel position within the screeen would be:

``playerScreenPosition = get_global_transform_with_canvas().get_origin()``

The objectile is a RigidBody and has an additional attribute ``direction`` which is applied as velocity while the object exists.

```
var direction : Vector2

func _integrate_forces(state):
	set_linear_velocity(direction) 
```

Depending if the mouse is above or below the character position I calculate an angle in which I accelerate the object.

```
func throw():	
	# mouse position on screen
	var mousePosition = get_viewport().get_mouse_position()
	
	# need to know where player is on screen
	var screenSize = get_viewport().get_visible_rect().size
	
	# approximation: player is in the middle of the screen
	var playerScreenPosition = screenSize / 2
	
	# look_direction.x is -1 for left and 1 for right
	
	# figure if the mouse is above or below the browser
	# higher than player = positive
	
	var verticalDistance = (mousePosition.y - playerScreenPosition.y) / screenSize.y
	
	if ammunition.ThrownSword > 0:
		var objectile = load("res://ThrownSword.tscn").instance()
		objectile.set_as_toplevel(true)

		# offset the sword from the player a bit
		objectile.position = position + (look_direction*20)
		objectile.thrower = self
		add_child(objectile)
		
		# accelerate object
		var throwDirection = look_direction.rotated(verticalDistance * PI * look_direction.x)
		var throwImpulse = throwDirection * throwSpeed		
		objectile.direction = throwImpulse
		
		# empty ammunition store
		ammunition.ThrownSword -= 1
```