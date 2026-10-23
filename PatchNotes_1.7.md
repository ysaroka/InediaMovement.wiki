### ☑️ 1) The character's collision logic with bushes has been updated.
- The character should no longer slow down when colliding with `small` bushes (at least, I’ve tried to make it work that way, but it still needs to be thoroughly tested).
- Improved character slowdown caused by various non-bush plants (spruce trees and other trees).
- The character's collision box has been slightly reduced, allowing the character to move a bit further into a bush before slowing down. In other words, lightly brushing against the outer branches of a bush will no longer cause the character to slow down.

The _BushClasses_ parameter has been removed, as it didn't serve much purpose (the same objects in the game could have different sizes).

### ☑️ *) Fixes:
- `DayZ 1.30`: In the paths to JSON configuration files in the scripts, backslashes have been replaced with forward slashes (just in case, as there is a suspicion that they might cause issues on some hosting platforms).

---

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/pakSHiw0/).

