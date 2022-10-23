Add a Particle System to the Player Node.  
Put it to zero gravity.  
Unset "Drawing - Local Coords" disconnects the particles from the emitter position

```python
func _physics_process(delta):
	# ...
	trail()

func trail():
	if abs(motion.x) > 0 or abs(motion.y) > 0:
		$Trail.emitting = true
	else:
		$Trail.emitting = false
```

