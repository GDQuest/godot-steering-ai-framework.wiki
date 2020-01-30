<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTSteeringBehavior #

**Extends:** 

## Description ##

Base class for all steering behaviors.

 Steering behaviors calculate the linear and the angular acceleration to be
 to the agent that owns them.

 The `calculate_steering` function is the entry point for all behaviors.
 Individual steering behaviors encapsulate the steering logic.

## Properties ##

Type | Name
 --- | --- 
bool | is_enabled
GSTSteeringAgent | agent

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent) -> void
GSTTargetAcceleration | func calculate_steering(acceleration: GSTTargetAcceleration) -> GSTTargetAcceleration

## Property Descriptions ##


### is\_enabled ###

`var is_enabled: bool`

If `false`, all calculations return zero amounts of acceleration.

### agent ###

`var agent: GSTSteeringAgent`

The AI agent on which the steering behavior bases its calculations.

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent) -> void`

### calculate\_steering ###

`func calculate_steering(acceleration: GSTTargetAcceleration) -> GSTTargetAcceleration`

Returns the `acceleration` modified with the behavior's desired amount of
 acceleration.
 