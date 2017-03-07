### The game doesn't start

Make sure the game was installed or manually extracted into the correct folder. Your `maps` folder should be at a location similar to `C:\Program Files (x86)\Steam\steamapps\sourcemods\iosoccer\maps`.

### I can't see some servers in the server browser

Make sure the checkbox for "Show Map List" at the bottom of the server browser is unchecked.

### Launch parameters don't work

Valve broke launch parameter support for Source SDK Base 2007 mods a while ago.  
A workaround is to go into your `TOOLS` section and set the launch parameters for Source SDK Base 2007.  
You need `-game "C:\Program Files (x86)\Steam\steamapps\sourcemods\iosoccer"` with your path as first parameter.  
As a side effect the game will show up as "Source SDK Base 2007" instead of "IOSoccer" in the friend list then.

### All kits are yellow in game

`Alt-tab` to desktop and `alt-tab` back to fix the kit color issue.

### The game crashed

Should your game crash, go to your `Source SDK Base 2007` folder (e.g. `$SteamDir\steamapps\XXXXX\Source SDK Base 2007`)
and look for the newest file ending in `.mdmp` (e.g. `hl2_4104_crash_2012_4_17T22_46_39C0.mdmp`).

This file contains information about where in the code the crash happened and helps the developer fix the bug you experienced.

Post a download link to the file in the [IOSoccer chat](http://chat.iosoccer.com).

### I have no console in game

~~Right-click `IOSoccer` in the game list, select `Properties`, `SET LAUNCH OPTIONS...` and add `-console` to the parameter list.~~ See above for launch parameters. Put -console at the end of the line.

### Some of my controls don't work (e.g. sprint)

Check your key bindings in the options menu.