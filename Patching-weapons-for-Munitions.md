**Munitions** was designed from the ground up to be easy-to-use for players and mod authors alike. I've included a number of features to make it easy to patch your favorite weapons for Munitions.

In the example below, we'll walk through the process of patching the vanilla combat rifle to use Munitions' .223 caliber ammo. **You will need FO4Edit to do this.**

# Prerequisites

## Download the quest resource plugin
Navigate to the **Miscellaneous Files** section and download the *Munitions Mod Author Resources* file. This file contains a small utility plugin called **Munitions Injection Quest Resource.esp** which we will use in the step-by-step walkthrough below.

# Patch process
## Load all necessary plugins in FO4Edit
Open FO4Edit and load the following plugins:
1. Munitions - An Ammo Expansion.esl (the main Munitions plugin)
2. Munitions Injection Quest Resource.esp (our utility plugin containing the quest records we will copy further down)
3. The plugin containing the desired weapon your 

## Copy the target weapon record as an override into a new plugin

## Add Munitions as a master to the new plugin

## Sort masters to ensure the load order is correct

## Change the weapon's Ammo and NPC Add Ammo List properties

## Copy the corresponding ammo injection quest as a new record into your plugin

# Verify and test
## In-game verification