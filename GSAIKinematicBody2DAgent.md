<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSAIKinematicBody2DAgent #

**Extends:** GSAISpecializedAgent

## Description ##

A specialized steering agent that updates itself every frame so the user does
 not have to using a KinematicBody2D

## Properties ##

Type | Name
 --- | --- 
KinematicBody2D | body
int | movement_type

## Methods ##

Type | Name
 --- | --- 
void | func _apply_steering(acceleration: GSAITargetAcceleration, delta: float) -> void

## Enumerations ##

### MovementType ###

```gdscript
const MovementType: Dictionary = {"COLLIDE":1,"POSITION":2,"SLIDE":0}
```

## Property Descriptions ##

### body ###

```gdscript
var body: KinematicBody2D
```

Setter | _set_body

The KinematicBody2D to keep track of

### movement\_type ###

```gdscript
var movement_type: int
```

The type of movement the body executes

## Method Descriptions ##

### \_apply\_steering <small>(virtual)</small> ###

```gdscript
func _apply_steering(acceleration: GSAITargetAcceleration, delta: float) -> void
```

Moves the agent's `body` by target `acceleration`.