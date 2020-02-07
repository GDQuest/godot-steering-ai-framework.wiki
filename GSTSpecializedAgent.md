<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTSpecializedAgent <small>(abstract)</small> #

**Extends:** GSTSteeringAgent

## Description ##

A base class for a specialized steering agent that updates itself every frame
 so the user does not have to. All other specialized agents derive from this.

## Properties ##

Type | Name
 --- | --- 
bool | calculate_velocities
bool | apply_linear_drag
bool | apply_angular_drag
float | linear_drag_percentage
float | angular_drag_percentage

## Methods ##

Type | Name
 --- | --- 
void | func _apply_steering(acceleration: GSTTargetAcceleration, delta: float) -> void

## Property Descriptions ##

### calculate\_velocities ###

```gdscript
var calculate_velocities: bool
```

If `true`, calculates linear and angular velocities based on the previous
 frame. When `false`, the user must keep those values updated.

### apply\_linear\_drag ###

```gdscript
var apply_linear_drag: bool
```

If `true` and `calculate_velocities` is true, interpolates
 the current linear velocity towards 0 by the `linear_drag_percentage` value.
 Does not apply to `RigidBody` and `RigidBody2D` nodes.

### apply\_angular\_drag ###

```gdscript
var apply_angular_drag: bool
```

If `true` and `calculate_velocities` is true, interpolates
 the current angular velocity towards 0 by the `angular_drag_percentage` value.
 Does not apply to `RigidBody` and `RigidBody2D` nodes.

### linear\_drag\_percentage ###

```gdscript
var linear_drag_percentage: float
```

The percentage between the current linear velocity and 0 to interpolate by if
 `calculate_velocities` and `apply_linear_drag` are true.
 Does not apply to `RigidBody` and `RigidBody2D` nodes.

### angular\_drag\_percentage ###

```gdscript
var angular_drag_percentage: float
```

The percentage between the current angular velocity and 0 to interpolate by if
 `calculate_velocities` and `apply_angular_drag` are true.
 Does not apply to `RigidBody` and `RigidBody2D` nodes.

## Method Descriptions ##

### \_apply\_steering <small>(virtual)</small> ###

```gdscript
func _apply_steering(acceleration: GSTTargetAcceleration, delta: float) -> void
```

Moves the agent's body by target `acceleration`.