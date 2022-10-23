When I press Shift while walking left or right I want to accelerate more.

"is_action_pressed" is just what it takes. If the pressed Shift-Key is recognized, increase the speed_multiplier.

```python
func move():
	var l = Input.is_action_pressed("left")
	var r = Input.is_action_pressed("right")
	var quick = Input.is_action_pressed("run")
	var speed_multiplier = 1
	if quick:
		speed_multiplier += 2
	if l and not r:
		motion.x = -1 * SPEED * speed_multiplier
	elif r and not l:
		motion.x = 1 * SPEED * speed_multiplier
	else:
		motion.x = 0
```