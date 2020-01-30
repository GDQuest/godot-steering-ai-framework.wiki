<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTAvoidCollisions #

**Extends:** GSTGroupBehavior

## Description ##

Steers the agent to avoid obstacles in its path. Approximates obstacles as
 spheres.

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, proximity: GSTProximity) -> void
bool | func _report_neighbor(neighbor: GSTSteeringAgent) -> bool

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, proximity: GSTProximity) -> void`

### \_report\_neighbor ###

`virtual func _report_neighbor(neighbor: GSTSteeringAgent) -> bool`

Callback for the proximity to call when finding neighbors. Keeps track of every `neighbor`
 that was found but only keeps the one the owning agent will most likely collide with.