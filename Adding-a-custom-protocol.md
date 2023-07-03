**<p align="center">🚨 Simulator's source code access is required to create a custom protocol 🚨</p>**

See exemple: [PDefault.gd](https://github.com/smallcluster/GDST/blob/main/Impl/PDefault.gd).

# Initial setup

Go to the `Impl` folder and create a new GDScript file with a new class inheriting from the base protocol like so:

```gdscript
extends Protocol
class_name MyProtocol # Same name as the file
```

Now you have to register your custom protocol in `ProtocolFactory.gd`:

```gdscript
extends Node
class_name ProtocolFactory

static func get_names() -> Array[String]:
	return ["default", "PReturn", "PReturnO2", "PReturnO2_final", "MyProtocol"] # <- HERE

static func build(id : int):
	if id == 0:
		return PDefault.new()
	elif id == 1:
		return PReturn.new()
	elif id == 2:
		return PReturnO2.new()
	elif id == 3:
		return PReturnO2_final.new()
	elif id == 4: # <- HERE
		return MyProtocol.new() 
	else:
		assert(false, "Unknow protocol id: "+str(id))
```

⚠️ Tests and list indexes must match.

⚠️ Protocol name has to be unique.

# Required overrides

In your custom protocol class, you will have to define a few required information.

## Base deployment

Defines the radius from the base where the presence of a drone prohibits deploying a new drone.

```gdscript
func get_max_dist_from_base() -> float:
	return my_dist
```

## Movement distance

Defines the maximum movement distance allowed for the search team's drone.

```gdscript
func get_max_move_dist() -> float:
	return my_dist
```

## States

Defines the default state which is used when resetting/switching protocols or loading tests.

```gdscript
func get_default_state() -> Dictionary:
	return {
		# REQUIRED STATES
		"id": 0,
		"active" : true,
		"position": Vector3.ZERO,
		"KILL" : false, # GODOT SIMULATION SPECIFIC (to unload drone object)
		# ADD YOUR STATES HERE:
		"my_state" : my_default_value,
		...
	}
```

## Vision

The simulator uses Godot's physics engine to query visible neighbors. You **must** define a collision shape representing a drone visibility zone.

```gdscript
func get_vision_shape() -> CollisionShape3D:
	return my_collision_shape
```

## Core algorithm : LOOK-COMPUTE-MOVE cycle

First all drones take a snapshot of their observable neighbors states which must be filtered here:

```gdscript
func look(state : Dictionary, neighbours : Array[Drone]) -> Array:
	return my_array_of_filtered_neighbours_states
```

Then all drones compute their next state according to their previously defined observation:

```gdscript
func compute(state : Dictionary, obs : Array, base_pos : Vector3) -> ExecReturn:
	var new_state = state.duplicate()
	# COMPUTE NEW_STATE VALUES
	# ...
	return ExecReturn.new(false, "", new_state)
```

⚠️ You have to manually calculate the new position yourself, for example:

```gdscript
new_state["position"] = pos + (new_pos - pos).normalized() * get_max_move_dist()
```

⚠️ If an instruction can fail (ex: choosing at least one visible neighbor) or an unwanted condition is met, one should return in this scenario a `ExecReturn(true, "my error message", next_state)` to use the non-blocking error handler from the simulator instead of the Godot debugger.

# Optional visualization

You can specify a set of meshes representing a drone vision shape, this set will be displayed for each drone if the `show vision` option is set by the user in the simulator UI.

```gdscript
func get_vision_meshes() -> Array[MeshInstance3D]:
	return [my_mesh1, my_mesh2, ...]
```
