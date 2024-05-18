# Introduction

This modification introduces into the game realistic effects of various factors (such as the character's load weight, terrain slope, surface type, collisions with bushes) on the character's movement speed.

The goal of this modification is to inject a bit more realism and immersion into these aspects of the game. It aims to eliminate situations where players with a load weight of 30+ kg sprint uphill through the forest at a speed of 25 km/h, or simply jog comfortably with a weight of 50+ kg. Naturally, such occurrences are unrealistic in real life.

This modification is a part of the [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173) modification but has been separated into its own modification since some players might not appreciate the ultra-realistic mechanics of [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173) but do like this particular mechanic. Therefore, if you are using [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173), you do not need to install this modification as it is already included there. If you connect both of these modifications together, "InediaMovement" will be completely ignored.

This modification is fully compatible with the [Syberia Project](https://steamcommunity.com/workshop/filedetails/?id=2569522069) modification and includes [settings](#syberiaprojectstrengthimpactfrom) for the influence of the Syberia "Strength" skill on the limitations of this mod.

### In two words about the mechanics.

The character has 5 movement speeds (the 5th being vanilla speed, without debuffs).

There are three speed debuffs, each of which can decrease the character's speed by a value from "1" to "4", and the load weight can even prevent them from running or walking:
* The character's load weight - the higher, the lower the character's movement speed.
* Terrain slope - the higher, the lower the character's movement speed.
* Surface types - can decrease the character's movement speed, the degree of which is configurable in the settings.

All these debuffs are cumulative. For example, if the character's load weight reduces their speed by "-2", and the terrain slope by "-1", then the character will ultimately receive a debuff of "-3" to movement speed.

These debuffs also stack with any other movement speed debuffs, such as the vanilla low health debuff, the stamina debuffs from [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173), or the limb injury debuffs from [InediaInfectedAI](https://steamcommunity.com/sharedfiles/filedetails/?id=3031784065).

There is also a mechanic that forces the character to switch to walking when in a bush.

***

# Configuration file

The configuration file is available here (created after server starts):

    %DayZserverDir%/profiles/Inedia/InediaMovementConfig.json

If an error is present in the configuration file, upon entering the game, the administrator will be issued a corresponding message, and the default configuration file will be used. However, to receive this message, it is necessary to add your SteamID to the admin config file (how to do this read [here](#admin-privileges-and-commands)). Also, administrators have access to the **\ireload** command, allowing them to reload the mod configuration without restarting the server.

If you have received this error message, it means you need to check your configuration file for errors.

First, check content of the config file using : [JSON validator](https://jsonlint.com/). Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

    %DayZserverDir%/profiles/crash_*.log

You don't need to update the configuration after the modification update. If certain parameters are not present, default values will be used. You should only add new parameters if you want to change the default value if it doesn't suit your needs.

You can always check the default configuration file [here](Default-configuration-file). This file is updated after each modification update.

# Admin privileges and commands

To access admin commands and functions, you need to add your SteamID to the administrators configuration file. This file will be created upon the server's first launch:

    %DayZserverDir%/profiles/Inedia/InediaAdminsConfig.json

⚠️ It's important that the SteamID is a string, otherwise, the configuration file will be completely ignored.

✅ Correct:

    {
        "AdminsSteamIds": ["77777777777777777", "78888888888888888"]
    }

❌ Incorrect:

    {
        "AdminsSteamIds": [77777777777777777, 78888888888888888]
    }

After adding the SteamID, the following testing commands become available for this player:
* **\ireload** - With this command, you can reload the game configuration file (InediaMovementConfig.json) without restarting the server. That is, after making changes to the configuration file, it is not necessary to restart the server, it is sufficient to execute this command. If there are errors in the configuration file after reloading, the default configuration file will be used, and a corresponding warning will be displayed in the in-game chat;
* **\imdebug** - Enables or disables debug messages about factors affecting character movement speed in the chat for the current administrator;

# Configuration options

***

### WeightRestrictionsHandlerIsActive

The parameter takes a boolean value, "0" or "1".

With this parameter, you can completely disable the influence of the load weight on the character's movement speed.

***

### WeakSlowdownIfLoadGreaterThanKg
### MediumSlowdownIfLoadGreaterThanKg
### StrongSlowdownIfLoadGreaterThanKg
### ExtremeSlowdownIfLoadGreaterThanKg
### ForcedWalkIfLoadGreaterThanKg
### MovementRestrictionIfLoadGreaterThanKg

The parameters accept float values from "0" to infinity.

Using these parameters, you can configure a speed debuff that the character will receive based on their load weight.

The type of debuff is clear from the parameter name, while you should specify the threshold weight at which the debuff is applied.

The stronger the debuff, the higher priority it has over other debuffs.

***

### SlopeRestrictionsHandlerIsActive

The parameter takes a boolean value, "0" or "1".

With this parameter, you can completely disable the influence of terrain slope on the character's movement speed.

***

### WeakSlowdownIfSlopeGreaterThanDegree
### MediumSlowdownIfSlopeGreaterThanDegree
### StrongSlowdownIfSlopeGreaterThanDegree
### ExtremeSlowdownIfSlopeGreaterThanDegree

The parameters accept float values from "0" to infinity.

Using these parameters, you can configure a speed debuff that the character will receive based on the terrain slope angle.

The type of debuff is understood from the parameter name, while the slope angle at which the debuff is applied should be specified.

The stronger the debuff, the higher its priority over other debuffs.

***

### SurfaceRestrictionsHandlerIsActive

The parameter takes a boolean value, "0" or "1".

With this parameter, you can completely disable the influence of surface type on the character's movement speed.

***

### SurfaceRoadSpeedReduction
### SurfaceGrassSpeedReduction
### SurfaceGrassTallSpeedReduction
### SurfaceForestSpeedReduction
### SurfaceStoneSpeedReduction
### SurfaceSandSpeedReduction
### SurfaceWaterSpeedReduction

The parameters accept integer values from "0" to "4".

Using these parameters, you can adjust the decrease in the character's speed depending on the surface they are running on. The type of surface is understood from the parameter name.

The decrease in speed can be one of four types:
* 1 (Weak)
* 2 (Medium)
* 3 (Strong)
* 4 (Extreme)

Set the value to "0" if the surface type does not affect the character's speed.

***

### ForcedWalkIfCharacterIsInBush

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, the character will not be able to run through bushes and will be forced to switch to walking when in bushes.

***

### SyberiaProjectStrengthImpactFrom
### SyberiaProjectStrengthImpactTo

The parameters accept float values from "0" to infinity.

These parameters will only work if you are using the [Syberia Project](https://steamcommunity.com/workshop/filedetails/?id=2569522069) mod.

Using these parameters, you can set a multiplier for the _*IfLoadGreaterThanKg_ and _*IfSlopeGreaterThanDegree_ parameters, thus affecting them depending on the "Strength" skill learned in "Syberia Project".

Let's break it down with an example using the parameter _WeakSlowdownIfLoadGreaterThanKg_ = 20 kg.

If we set these multipliers to "0.9" for _SyberiaProjectStrengthImpactFrom_ and "1.3" for _SyberiaProjectStrengthImpactTo_, then at the "0" level of the "Strength" skill, the value of the parameter _WeakSlowdownIfLoadGreaterThanKg_ will be:

    WeakSlowdownIfLoadGreaterThanKg = 20 * 0.9 = 18

So, the character will receive a speed debuff starting from an encumbrance weight of 18 kg.

At the "100" level of the "Strength" skill, the multiplier "1.3" will be used:

    WeakSlowdownIfLoadGreaterThanKg = 20 * 1.3 = 26

Thus, the character will receive the speed debuff only when the encumbrance weight reaches 26 kg.

The multiplier linearly changes from "0.9" to "1.3" depending on the level of the "Strength" skill.

***

# Reporting bugs

Before reporting a bug, it is very important to read this:
* [I set some parameters in configuration file, but server ignores them](FAQ#i-set-some-parameters-in-configuration-file-but-server-ignores-them)

When writing a report, please mention that you have read these points in the FAQ, otherwise you will be asked to review them.

It is also desirable to attach your configuration file.

You can report a bug [here](https://github.com/ysaroka/InediaMovement/issues) by creating a issue.

Or report to e-mail: [inedia49@gmail.com](mailto:inedia49@gmail.com)

***

# You can use this mod on your server, but repack and re-uploading is not allowed.

Copyright [johnkind](https://steamcommunity.com/id/johnkind/). This item is not authorized for posting on Steam, except under the Steam account [johnkind](https://steamcommunity.com/id/johnkind/).
