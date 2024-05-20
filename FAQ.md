* [I set some parameters in configuration file, but server ignores them](#i-set-some-parameters-in-configuration-file-but-server-ignores-them)
* [Where can I view the default configuration file?](#where-can-i-view-the-default-configuration-file)
* [How can I disable speed restrictions under certain conditions?](#how-can-i-disable-speed-restrictions-under-certain-conditions)

***

### I set some parameters in configuration file, but server ignores them

If there is an parse error in configuration file, the server will ignore all parameters from the configuration file and will use the default parameters.

If for some reason server ignores parameters from configuration file - check content of the config file using:

JSON validator: https://jsonlint.com

Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

    %DayZserverDir%/profiles/crash_*.log

***

### Where can I view the default configuration file?

If you've changed a parameter and want to revert it back without deleting the current configuration file, you can check the current configuration file with default values [here](Default-configuration-file). It gets updated after each modification update.

***

### How can I disable speed restrictions under certain conditions?

Sometimes, under certain conditions, it is necessary to disable the influence of load weight, terrain slope, etc., on the character's speed.

For example, this might be needed in situations where the character equips a modded exoskeleton or activates a certain medical status.

To disable speed restrictions, simply override the _InediaMovement_Restrictions.AllRestrictionsAreActive(...)_ method in your modification, returning "false" when specific conditions are met:

    modded class InediaMovement_Restrictions
    {
        override static bool AllRestrictionsAreActive(PlayerBase player)
        {
            if ( #your conditions# ) {
                // If the method returns false, all handlers affecting the character's speed will cease to do so.
                return false;
            }

            return true;
        }
    }

The check is performed once per second, so keep this in mind and avoid placing heavy functions there.

***

