<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTMatchOrientation #

**Extends:** GSTSteeringBehavior

## Description ##

Calculates an angular acceleration to match an agent's orientation to that of
 its target. Attempts to make the agent arrive with zero remaining angular
 velocity.

## Properties ##

Type | Name
 --- | --- 
GSTAgentLocation | target
float | alignment_tolerance
float | deceleration_radius
float | time_to_reach

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, target: GSTAgentLocation) -> void

## Property Descriptions ##


### target ###

`var target: GSTAgentLocation`

The target orientation for the behavior to try and match rotations to.

### alignment\_tolerance ###

`var alignment_tolerance: float`

The amount of distance in radians for the behavior to consider itself close
 enough to be matching the target agent's rotation.

### deceleration\_radius ###

`var deceleration_radius: float`

The amount of distance in radians from the goal to start slowing down.

### time\_to\_reach ###

`var time_to_reach: float = 0.1`

The amount of time to reach the target velocity

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, target: GSTAgentLocation) -> void`