<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTPursue #

**Extends:** GSTSteeringBehavior

## Description ##

Calculates an acceleration to make an agent intercept another based on the
 target agent's movement.

## Properties ##

Type | Name
 --- | --- 
GSTSteeringAgent | target
float | predict_time_max

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, target: GSTSteeringAgent, predict_time_max: float = 1) -> void

## Property Descriptions ##


### target ###

`var target: GSTSteeringAgent`

The target agent that the behavior is trying to intercept.

### predict\_time\_max ###

`var predict_time_max: float`

The maximum amount of time in the future the behavior predicts the target's
 location.

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, target: GSTSteeringAgent, predict_time_max: float = 1) -> void`