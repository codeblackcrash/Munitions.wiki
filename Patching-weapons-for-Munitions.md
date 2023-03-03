Munitions was designed from the ground up to be easy-to-use for players and mod authors alike. I've included a number of features to make it easy to patch your favorite weapons for Munitions.

In the example below, we'll walk through the process of patching the vanilla combat rifle to use Munitions' .223 caliber ammo. **You will need FO4Edit to do this.**

# Prerequisites

## Download the quest resource plugin.
Navigate to the **Miscellaneous Files** section and download the *Munitions Mod Author Resources* file.

# Patch process
## Step 2: Load all necessary plugins in FO4Edit.

## Copy the target weapon record as an override into a new plugin.

## Add Munitions as a master to the new plugin.

## Sort masters to ensure the load order is correct.

## Change the weapon's Ammo and NPC Add Ammo List properties.

## Copy the corresponding ammo injection quest as a new record into your plugin.

# Verify and test
## In-game verification