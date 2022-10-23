While in air it is possible to execute an additional jump.

When only **JUMP_SPEED** is added to **motion** the added jump height gets smaller and smaller the further progressed the jump already is.

Therefor:
`motion.y -= motion.y+JUMP_SPEED`

```python
var jumpsInProgress = 0

func apply_gravity():
	if not is_on_floor():
		motion.y += GRAVITY
		pass
	elif is_on_ceiling():
		motion.y = 1
	elif motion.y > 0: 
		# implies "not on ceiling" and also "on floor". 
		# Always stick to floor.
		jumpsInProgress = 0
		motion.y =  0

func jump():
	if jumpsInProgress > 1:
		return
	if is_on_floor() and Input.is_action_just_pressed("jump"):
		jumpsInProgress = 1
		motion.y -= JUMP_SPEED
		#$SoundJump.play()
	elif Input.is_action_just_pressed("jump"):
		jumpsInProgress = 2
		motion.y -= motion.y+JUMP_SPEED
```