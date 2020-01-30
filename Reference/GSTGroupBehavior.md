<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTGroupBehavior #

**Extends:** GSTSteeringBehavior

## Description ##

Base type for group-based steering behaviors.

## Properties ##

Type | Name
 --- | --- 
GSTProximity | proximity

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, proximity: GSTProximity) -> void
bool | func _report_neighbor(neighbor: GSTSteeringAgent) -> bool

## Property Descriptions ##


### proximity ###

`var proximity: GSTProximity`

Container to find neighbors of the agent and calculate group behavior.

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, proximity: GSTProximity) -> void`

### \_report\_neighbor ###

`virtual func _report_neighbor(neighbor: GSTSteeringAgent) -> bool`

Internal callback for the behavior to define whether or not a member is
 relevant