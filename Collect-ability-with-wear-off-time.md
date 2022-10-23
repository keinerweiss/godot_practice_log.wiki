Idea: run into an object and get an ability (or change an ability) which will be active until it wears off.

I wanted to have it generic, so I can invent other capabilities that work the same way.

So, when I run into an specific object I get the new ability "attached". The capability's value can be anything. It's the receiver that evaluates the effect it should have.

When I then come to execute an action that would potentially have modifiers, I query my abilities list if I have the ability and modify the values accordingly. Else not.

# Base Class for "Ability"

```python
extends Area2D

var modificator

func _ready():
	modificator = {
		"noop": {
			"value": 0,
			"wear_off": 0
		}
	}

func get_modificator():
	return modificator

func _on_Ability_Doublejump_body_entered(body):
	body.attach_ability(get_modificator())
```

# Extended Ability "double_jump"

```python
extends "res://Ability.gd"

func _ready():
	modificator = {
		"max_jumps": {
			"value": 2,
			"wear_off": 5
		}	
	}
```

# The ability handling

When the ability is added, I start a dynamic timer, which I then add to the Scene.
Once it times out, I remove the timer from the scene as well as the ability.

The "get_ability" function only returns the value. "wear_off" is only interesting for the timer.

``` python
var abilities = {}

func attach_ability(modifiers):
	var isolatedAbility
	var timer
	for mod in modifiers.keys():
		if abilities.has(mod):
			print("Skipped attach of "+mod)
		else:
			isolatedAbility = modifiers[mod]
			abilities[mod] = isolatedAbility
			timer = Timer.new()
			timer.wait_time = modifiers[mod]["wear_off"]
			timer.one_shot = true
			timer.autostart = true
			timer.connect("timeout", self, "detach_ability", [{mod:isolatedAbility}, timer])
			add_child(timer)
			print("Attached "+mod)

func detach_ability(ability_timedout, timer):
	var mod = ability_timedout.keys()[0]
	print("Detaching "+str(mod))
	abilities.erase(mod)
	remove_child(timer)

func get_ability(find_modifier, default):
	if abilities.has(find_modifier):
		return abilities[find_modifier].value
	else:
		return default
```

# Implementing by the example of the double jump

It is important to limit the times "get_ability" is accessed as its evaluation is only needed under certain circumstances.

```python
func jump():
	var jumped = Input.is_action_just_pressed("jump")
	var max_jumps = 1
	if jumped:
		max_jumps = get_ability("max_jumps", 1)
	if jumpsInProgress >= max_jumps:
		return
	if is_on_floor() and jumped:
		jumpsInProgress = 1
		motion.y -= JUMP_SPEED
	elif jumped:
		jumpsInProgress += 1
		motion.y -= motion.y+JUMP_SPEED
```