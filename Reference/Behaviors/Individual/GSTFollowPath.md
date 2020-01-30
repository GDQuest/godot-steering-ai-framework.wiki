<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTFollowPath #

**Extends:** GSTArrive

## Description ##

Produces a linear acceleration that moves the agent along the specified path.

## Properties ##

Type | Name
 --- | --- 
GSTPath | path
float | path_offset
bool | is_arrive_enabled
float | prediction_time

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, path: GSTPath, path_offset: float = 0, prediction_time: float = 0) -> void

## Property Descriptions ##


### path ###

`var path: GSTPath`

The path to follow and travel along.

### path\_offset ###

`var path_offset: float`

The distance along the path to generate the next target position.

### is\_arrive\_enabled ###

`var is_arrive_enabled: bool`

Whether to use `GSTArrive` behavior on an open path.

### prediction\_time ###

`var prediction_time: float`

The amount of time in the future to predict the owning agent's position along
 the path. Setting it to 0.0 will force non-predictive path following.

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, path: GSTPath, path_offset: float = 0, prediction_time: float = 0) -> void`