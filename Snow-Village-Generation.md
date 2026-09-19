# Types
There are two types of Snow Villages that can generate
* Vanilla Ice and Fire's
* Better Snow Village mod's

Since Better Snow Villages mod's ones can generate differently while using the same config settings as Vanilla Ice and Fire's, both types are allowed to generate by default.

# Vanilla Ice and Fire
The configurations can be found in **Mod Options -> Base Snow Village Generator**.

Better Snow Village mod does not provide additional generation settings besides the following:
* Generating a Waystones mod Waystone point
* Generating a Bountiful mod Bounty Board

# Better Snow Village
The configurations can be found in **Mod Options -> Better Snow Villages -> Better Snow Village Generator**.
* Vanilla Config - Use vanilla Ice and Fire's config settings with the exception of the better snow village generation toggle. _Default: false_
* Generator - An important setting that determines if generation is like Vanilla Ice and Fire or Vanilla 1.12's Villages. _Default: MapGenStructure_
1. [WorldGenerator] Like Vanilla Ice and Fire and safe to use with **Vanilla Config** enabled.
1. [MapGenStructure] Like Vanilla 1.12 Villages, however it is not safe to use with **Vanilla Config** enabled. **Generate Chance** will be ignored and **Minimum Distance** will be converted into chunk distance. It has the benefit of allowing the `/bettersnowvillages locate` to work and fundamentally fixes the "Ice and Fire loaded a new chunk... causing cascading worldgen lag" seen in logs.

# Recommendations
Simple recommendations to balance out how often Vanilla Ice and Fire Snow Villages and Better variants generate.
## Default
* Vanilla Snow Villages not changed at all
* Better Snow Villages not changed at all

## Migrate Vanilla Ice and Fire's
* Disable Vanilla Snow Village generation in Ice and Fire's config
* Set **Better Snow Village Generator** to: _WorldGenerator_
* Set **Better Snow Village With Vanilla Config** to: _true _

## Replace Vanilla Ice and Fire's
* Disable Vanilla Snow Village generation in Ice and Fire's config
* Set **Better Snow Village Minimum Distance** to: _320_ (Compared to a Vanilla 1.12 Village using 512)