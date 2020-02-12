<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSAIPursue #

**Extends:** GSAISteeringBehavior

## Description ##

Calculates an acceleration to make an agent intercept another based on the
 target agent's movement.

## Properties ##

Type | Name
 --- | --- 
GSAISteeringAgent | target
float | predict_time_max

## Methods ##

Type | Name
 --- | --- 

## Property Descriptions ##

### target ###

```gdscript
var target: GSAISteeringAgent
```

The target agent that the behavior is trying to intercept.

### predict\_time\_max ###

```gdscript
var predict_time_max: float
```

The maximum amount of time in the future the behavior predicts the target's
 location.