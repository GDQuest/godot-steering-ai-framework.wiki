<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GSTProximity #

**Extends:** Reference

## Description ##

Base container type that stores data to find the neighbors of an agent.

## Properties ##

Type | Name
 --- | --- 
GSTSteeringAgent | agent
Array | agents

## Methods ##

Type | Name
 --- | --- 
void | func _init(agent: GSTSteeringAgent, agents: Array) -> void
int | func _find_neighbors(callback: FuncRef) -> int

## Property Descriptions ##


### agent ###

`var agent: GSTSteeringAgent`

The owning agent whose neighbors are found in the group

### agents ###

`var agents: Array`

The agents who are part of this group and could be potential neighbors

## Method Descriptions ##


### \_init ###

`func _init(agent: GSTSteeringAgent, agents: Array) -> void`

### \_find\_neighbors ###

`virtual func _find_neighbors(callback: FuncRef) -> int`

Returns a number of neighbors based on a `callback` function.
 
 `_find_neighbors` calls `callback` for each agent in the `agents` array and
 adds one to the count if its `callback` returns true.