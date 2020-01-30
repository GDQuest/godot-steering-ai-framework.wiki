<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTArrive #

**Extends:** GSTSteeringBehavior

## Description ##

Calculates acceleration to take an agent to its target's location. The
 calculation attempts to arrive with zero remaining velocity.

## Properties ##

Type | Name
 --- | --- 
GSTAgentLocation | target
float | arrival_tolerance
float | deceleration_radius
float | time_to_reach

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, target: GSTAgentLocation) -> void

## Property Descriptions ##


### target ###

`var target: GSTAgentLocation`

Target agent to arrive to.

### arrival\_tolerance ###

`var arrival_tolerance: float`

Distance from the target for the agent to be considered successfully
 arrived.

### deceleration\_radius ###

`var deceleration_radius: float`

Distance from the target for the agent to begin slowing down.

### time\_to\_reach ###

`var time_to_reach: float`

Represents the time it takes to change acceleration.

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, target: GSTAgentLocation) -> void`