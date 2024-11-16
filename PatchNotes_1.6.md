### ☑️ 1) Added support for TerjeMods (Syberia 2.0).
Added compatibility with "TerjeSkills" and "TerjeMedicine" (Syberia 2.0).

As in "Syberia Project", the restrictions of "InediaMovement" are affected only by the strength skill level, and no perks have any effect.

I also removed the effect of the Strength skill on the weight-to-speed movement multiplier because I noticed that in "TerjeSkills", when strength is leveled up, the character’s current weight decreases significantly. A character with a load weight of about 100 kg, after increasing strength by +50, weighs only about 50 kg, i.e., half as much. This likely makes the weight-to-speed mechanic too casual, and you may need to adjust the _*SlowdownIfLoadGreaterThanKg_ parameters by lowering them, but there's nothing I can do about that.

Over time, after testing, it will become clear which _*SlowdownIfLoadGreaterThanKg_ values will be optimal for use with "TerjeSkills", and this will be added to the compatibility recommendations.

The configuration parameters _SyberiaProjectStrengthImpactFrom/To_ have been removed, their values are now hardcoded in the code and cannot be changed.

### ☑️ *) Fixes:
- The "Cant find variable m_sybstats" issue causing the server crash has been fixed.
- Fixed an issue where the Chinese Simplified language was not activated.
