<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSAIRigidBody3DAgent #

**Extends:** GSAISpecializedAgent

## Description ##

A specialized steering agent that updates itself every frame so the user does
 not have to using a RigidBody

## Properties ##

Type | Name
 --- | --- 
RigidBody | body

## Methods ##

Type | Name
 --- | --- 
void | func _apply_steering(acceleration: GSAITargetAcceleration, _delta: float) -> void

## Property Descriptions ##

### body ###

```gdscript
var body: RigidBody
```

Setter | _set_body

The RigidBody to keep track of

## Method Descriptions ##

### \_apply\_steering <small>(virtual)</small> ###

```gdscript
func _apply_steering(acceleration: GSAITargetAcceleration, _delta: float) -> void
```

Moves the agent's `body` by target `acceleration`.