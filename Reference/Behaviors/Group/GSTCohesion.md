<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTCohesion #

**Extends:** GSTGroupBehavior

## Description ##

Calculates an acceleration that attempts to move the agent towards the center
 of mass of the agents in the area defined by the `GSTProximity`.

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

Callback for the proximity to call when finding neighbors. Adds `neighbor`'s position
 to the center of mass of the group.