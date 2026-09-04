## Sys-botbase

This controller type connects to a Switch with sys-botbase installed. Input the Switch's ip address into the Device IP box and hit connect.

Sometimes it will connect fine but none of the macro inputs will work on anything other than the home menu. This happens because the Switch is picking one of the other controllers to use and is ignoring the fake controller sys-botbase creates. If this happens you need to disconnect any other controllers and dock the joycons. Use a macro to start the game. Toggling Enable Virtual Controller a few times after opening the game can also help resolve issues.

## Rosalina IR

This controller type connects to a 3ds running Luma3DS CFW. Hit `L + DPadDown + Select` to open the rosalina menu. Navigate to Miscellaneous options and hit Start InputRedirection. If it successfully starts you will now see your device ip in the top right of the rosalina menu. Put this into the Device IP box and hit connect.

*Note: On gen 7 games you must also follow [gen 7 setup](https://github.com/zachspang/ShinyAssistant/wiki/Gen-7-Setup) for this to work.*

If your 3ds loses internet connection the device will seem to crash/freeze. Going into the rosalina menu and disabling InputRedirection will unfreeze the game.


## XInput

This controller type creates a virtual xbox 360 controller. This can be used by the majority of applications with controller support such as emulators or NXBT.