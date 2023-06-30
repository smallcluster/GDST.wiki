# Adding a custom protocol


## Initial setup
Go to the `Impl` folder and create a new GDScript file with a new class inneriting from the base protocol like so:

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
	elif id == 4:               # <- HERE
		return MyProtocol.new() 
	else:
		assert(false, "Unknow protocol id: "+str(id))
```

⚠️ Tests cases and list indexes must match.

## Required overrides


```gdscript
func get_max_move_dist() -> float:
	return 0.3
```

```gdscript
func get_max_dist_from_base() -> float:
	return 3 * 0.3
```

```gdscript
func get_default_state() -> Dictionary:
	return {
		"id": 0,
		"active" : true,
		"position": Vector3.ZERO,
		
		# GODOT SIMULATION SPECIFIC (to unload drone object)
		"KILL" : false
	}
```

```gdscript
func get_vision_shape() -> CollisionShape3D:
	var collision = CollisionShape3D.new()
	collision.shape = SphereShape3D.new()
	collision.shape.radius = 7*0.3
	return collision
```

```gdscript
func look(state : Dictionary, neighbours : Array[Drone]) -> Array:
	return []
```

```gdscript
func compute(state : Dictionary, obs : Array, base_pos : Vector3) -> ExecReturn:
	return ExecReturn.new(false, "", state)
```





## Visualisation

You can specify a set of meshs representing a drone vision shape, this set will be displayed for each drone if the show vision option is set in the simulator.

```gdscript
func get_vision_meshes() -> Array[MeshInstance3D]:
	return [my_mesh1, my_mesh2, ...]
```

See exemple in [PReturnO2_final](https://github.com/smallcluster/GDST/blob/main/Impl/PReturnO2_final.gd).