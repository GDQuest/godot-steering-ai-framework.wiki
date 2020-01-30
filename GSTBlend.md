<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTBlend #

**Extends:** GSTSteeringBehavior

## Description ##

Blends multiple steering behaviors into one, and returns a weighted
 acceleration from their calculations.

 Stores the behaviors internally as dictionaries of the form
 {
 	behavior : GSTSteeringBehavior,
 	weight : float
 }

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent) -> void
void | func add(behavior: GSTSteeringBehavior, weight: float) -> void
Dictionary | func get_behavior_at(index: int) -> Dictionary

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent) -> void`

### add ###

`func add(behavior: GSTSteeringBehavior, weight: float) -> void`

Appends a behavior to the internal array along with its `weight`.
 

### get\_behavior\_at ###

`func get_behavior_at(index: int) -> Dictionary`

Returns the behavior at the specified `index`, or an empty `Dictionary` if
 none was found.
 