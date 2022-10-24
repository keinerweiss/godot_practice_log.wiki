Controller Keys have to be defined in the Project settings and are addressed like keyboard keys with the exception of the sticks. They can have a value between 0 and the max depending on how far turned.

Usually max left is 0.5 and max right is also 0.5 but left should go negative.

With the stick you can only go in one direction, the other direction is always zero.
When pressing the two keybord buttons at the same time, they should cancel each other out.

```python
func move():
	var l = -Input.get_action_raw_strength("left")
	var r = Input.get_action_raw_strength("right")
	var direction_x = l + r
	if r or l:
		motion.x = direction_x * SPEED
	else:
		motion.x = 0
```