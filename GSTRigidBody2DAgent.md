<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTRigidBody2DAgent #

**Extends:** GSTSpecializedAgent

## Description ##

A specialized steering agent that updates itself every frame so the user does
 not have to using a RigidBody2D

## Properties ##

Type | Name
 --- | --- 
RigidBody2D | body

## Methods ##

Type | Name
 --- | --- 
void | func _apply_steering(acceleration: GSTTargetAcceleration, delta: float) -> void

## Property Descriptions ##

### body ###

{{< highlight gdscript  >}}var body: RigidBody2D{{< / highlight >}}

Setter | _set_body

The RigidBody2D to keep track of

## Method Descriptions ##

### \_apply\_steering <small>(virtual)</small> ###

{{< highlight gdscript  >}}func _apply_steering(acceleration: GSTTargetAcceleration, delta: float) -> void{{< / highlight >}}

Moves the agent's `body` by target `acceleration`.