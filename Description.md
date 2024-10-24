# Introduction

This modification introduces into the game realistic effects of various factors (such as the character's load weight, terrain slope, surface type, collisions with bushes) on the character's movement speed.

The goal of this modification is to inject a bit more realism and immersion into these aspects of the game. It aims to eliminate situations where players with a load weight of 30+ kg sprint uphill through the forest at a speed of 25 km/h, or simply jog comfortably with a weight of 50+ kg. Naturally, such occurrences are unrealistic in real life.

List of factors influencing character movement speed:
* Character load weight;
* Slope of terrain;
* Type of surface (road, grass, forest, etc.);
* Character footwear;
* Character collisions with bushes;

If the default settings seem too hardcore, this mod has a parameter [CumulativeSpeedReductionIsActive](#cumulativespeedreductionisactive), which, when disabled, will stop speed debuffs from stacking and will instead just select the maximum debuff. This significantly reduces the impact on speed for a more casual experience, though at the expense of realism.

This modification is a part of the [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173) modification but has been separated into its own modification since some players might not appreciate the ultra-realistic mechanics of [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173) but do like this particular mechanic. Therefore, if you are using [InediaStamina](https://steamcommunity.com/sharedfiles/filedetails/?id=2990236173), you do not need to install this modification as it is already included there. If you connect both of these modifications together, "InediaMovement" will be completely ignored.

This modification is fully compatible with the [Syberia Project](https://steamcommunity.com/workshop/filedetails/?id=2569522069) modification and includes [settings](#syberiaprojectstrengthimpactfrom) for the influence of the Syberia "Strength" skill on the limitations of this mod.

### In two words about the mechanics.

The character has 5 movement speeds (the 5th being vanilla speed, without debuffs).

There are three speed debuffs, each of which can decrease the character's speed by a value from "1" to "4", and the load weight can even prevent them from running or walking:
* The character's load weight - the higher, the lower the character's movement speed.
* Terrain slope - the higher, the lower the character's movement speed.
* Surface types - can decrease the character's movement speed, the degree of which is configurable in the settings.

All these debuffs are cumulative. For example, if the character's load weight reduces their speed by "2", and the terrain slope by "1", then the character will ultimately receive a debuff of "3" to movement speed. However, the modification includes the parameter [CumulativeSpeedReductionIsActive](#cumulativespeedreductionisactive), which, when disabled, will stop speed debuffs from stacking and will instead just select the maximum debuff. This significantly reduces the impact on speed for a more casual experience, though at the expense of realism.

The final speed debuff is reduced by "2" if the character is under the effect of adrenaline, and if the "Syberia Project" mod is used, it is reduced by the level of adrenaline applied.

There is also a mechanic that forces the character to switch to walking when in a bush.

If you need to disable speed debuffs in your scripts under certain conditions, use the specially designed method for this. Learn how to do it [here](FAQ#how-can-i-disable-speed-restrictions-under-certain-conditions).

***

# Configuration file

The configuration file is available here (created after server starts):

    %DayZserverDir%/profiles/Inedia/InediaMovementConfig.json

If an error is present in the configuration file, upon entering the game, the administrator will be issued a corresponding message, and the default configuration file will be used. However, to receive this message, it is necessary to add your SteamID to the admin config file (how to do this read [here](#admin-privileges-and-commands)). Also, administrators have access to the **\ireload** command (entered in the game chat), allowing them to reload the mod configuration without restarting the server.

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

After adding your SteamID, you will become an administrator, and if there are any errors in the configuration file, you will receive a notification about them in the game chat when joining the server as an administrator.

Also after adding the SteamID, the following testing commands (entered in the game chat) become available for this player:
* **\ireload** - With this command, you can reload the game configuration file (InediaMovementConfig.json) without restarting the server. That is, after making changes to the configuration file, it is not necessary to restart the server, it is sufficient to execute this command. If there are errors in the configuration file after reloading, the default configuration file will be used, and a corresponding warning will be displayed in the in-game chat;
* **\imdebug** - Enables or disables debug messages about factors affecting character movement speed in the chat for the current administrator;

# Configuration options

***

### NotificationsType

The parameter takes a integer values from "0" to "2".

With this parameter, you can change the type of informational messages displayed by this mod or disable them entirely:
* **0** - all informational messages will be disabled;
* **1** - informational messages will be displayed in the game chat;
* **2** - informational messages will be displayed in a pop-up notification;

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

The parameters accept float values from "-1" to infinity.

Using these parameters, you can configure a speed debuff that the character will receive based on their load weight.

The type of debuff is clear from the parameter name, while you should specify the threshold weight at which the debuff is applied.

The stronger the debuff, the higher priority it has over other debuffs.

By setting the parameter value to "-1", you will disable the check for the corresponding condition.

If _WeightRestrictionsHandlerIsActive_ parameter is disabled, this parameters will not work.

***

### SlopeRestrictionsHandlerIsActive

The parameter takes a boolean value, "0" or "1".

With this parameter, you can completely disable the influence of terrain slope on the character's movement speed.

***

### WeakSlowdownIfSlopeGreaterThanDegree
### MediumSlowdownIfSlopeGreaterThanDegree
### StrongSlowdownIfSlopeGreaterThanDegree
### ExtremeSlowdownIfSlopeGreaterThanDegree
### ForcedWalkIfSlopeGreaterThanDegree
### MovementRestrictionIfSlopeGreaterThanDegree

The parameters accept float values from "-1" to infinity.

Using these parameters, you can configure a speed debuff that the character will receive based on the terrain slope angle.

The type of debuff is understood from the parameter name, while the slope angle at which the debuff is applied should be specified.

The stronger the debuff, the higher its priority over other debuffs.

By setting the parameter value to "-1", you will disable the check for the corresponding condition.

Regarding the parameter _MovementRestrictionIfSlopeGreaterThanDegree_, it is disabled by default, meaning it is set to "-1" due to its not very correct implementation. Because of the way slope is determined in this modification (based on the character's position now and a second ago), there is no way to determine the moment when the character can move again after this restriction is enabled, as they are standing still and the slope angle of the surface is currently "0". Therefore, the restriction is only disabled when the character turns 60 degrees. This allows players to slowly bypass this restriction by turning the character and moving in bursts, and this should be kept in mind if you decide to use this parameter.

If _SlopeRestrictionsHandlerIsActive_ parameter is disabled, this parameters will not work.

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
### SurfaceSnowSpeedReduction

The parameters accept integer values from "0" to "4".

Using these parameters, you can adjust the decrease in the character's speed depending on the surface they are running on. The type of surface is understood from the parameter name.

The decrease in speed can be one of four types:
* 1 (Weak)
* 2 (Medium)
* 3 (Strong)
* 4 (Extreme)

Set the value to "0" if the surface type does not affect the character's speed.

Please note that the parameter _SurfaceSnowSpeedReduction_ only affects the vanilla snow (Sakhal map) and does not affect modded snow.

If _SurfaceRestrictionsHandlerIsActive_ parameter is disabled, this parameters will not work.

***

### SurfaceFootwearSpeedImpact

With this parameter, you can adjust the impact (both negative and positive) of the character's footwear on the speed reduction introduced by the _Surface*SpeedReduction_ parameters.

For example, this is how you can make "Athletic Shoes" provide "+1" impact to movement speed:

    "SurfaceFootwearSpeedImpact": {
        "AthleticShoes_ColorBase": 1
    },

In this case, for example, if the character is running on any surface that reduces their speed by "1", they will not experience a speed reduction from the surface type due to the "+1" impact from "Athletic Shoes".

Since the impact supports both positive and negative values, a trick can be employed here to configure uncomfortable footwear that generates a negative impact, which will either sum up with the surface debuff or independently impose a debuff if there is no surface debuff present.

For example, you can make it so that the character always receives a speed reduction while wearing "Flat Shoes":

    "SurfaceFootwearSpeedImpact": {
        "Ballerinas_ColorBase": -1
    },

In this case, the character's speed will decrease by "1" if they are wearing "Flat Shoes". And if they are simultaneously running on a surface that reduces their speed by "1", such as forest, they will experience a speed reduction of "2".

Also, there is a pseudo-class of footwear "Barefoot", which can be used to adjust the impact if the character is barefoot.

The speed impact ranges from "-4" to "4" and only takes integer values.

The footwear class name is case-insensitive, and basic classes are also supported.

If _SurfaceRestrictionsHandlerIsActive_ parameter is disabled, this parameter will not work.

***

### ForcedWalkIfCharacterIsInBush

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, the character will not be able to run through bushes and will be forced to switch to walking when in bushes.

***

### BushClasses

With this parameter, you can customize the collision logic between the character and various objects.

If the class of an object is present in this parameter, the collision logic for that object will take priority over the default logic implemented in this modification.

For example, this is how we can enable collisions with the custom tree class "ExampleTreeClass":

    "BushClasses": {
        "ExampleTreeClass": 1
    },

In this case, when the character intersects with the "ExampleTreeClass" tree, they will slow down as if they were coming into contact with bushes.

And this is how you can disable collisions with objects that have collisions enabled by default:

    "BushClasses": {
        "BushHard_b_crataegusLaevigata_2s": 0
    },

In this case, the player will run through the "BushHard_b_crataegusLaevigata_2s" bush without slowing down, while slowing down when coming into contact with any other bushes.

The class name is case-sensitive, and base classes are not supported.

***

### CumulativeSpeedReductionIsActive

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, speed debuffs will stack, which is quite realistic but may seem like a hardcore mechanic.

If you disable this parameter, instead of stacking debuffs, the maximum debuff will be selected, significantly casualizing the impact on speed at the expense of realism.

Disable this parameter if the speed impact mechanic seems too hardcore for you.

By default, this parameter is enabled.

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

# You can use this mod on your server, but repack and re-uploading is not allowed.

Copyright [johnkind](https://steamcommunity.com/id/johnkind/). This item is not authorized for posting on Steam, except under the Steam account [johnkind](https://steamcommunity.com/id/johnkind/).
