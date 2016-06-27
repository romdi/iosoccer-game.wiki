Before we start, all _credit to h0w and Strider_ from the old IOS forums who initially spent the time to put together this tutorial. I will be rewording certain aspects to bring the tutorial up to date.

### Source SDK

Model Viewer is found within a Steam tool called Source SDK (Not SDK 2007 or 2013 - just Source SDK). To install Source SDK, please follow the steps below.

* Double click your steam icon in your windows tray on the bottom right of your screen.
* Hover your mouse cursor over Library at the top of Steam and select "Tools".
* Source SDK will be in the list there (if it says "Ready to play" it is installed).
* To install double click it, and click through the nexts and finish.

## Configuring Source SDK with IOS

There are two ways we can configure Source SDK with IOS - Semi-Automatic or Manually - I highly recommend Semi-Automatic.

### Option 1: Semi-Automatic

Step 1: 
* Open SourceSDK
* Make your "Engine Version" "Source Engine 2007"
* Click the "Current Game" dropdown, select any game from that dropdown if it allows you.

Step 1.5: Only if you click "edit game configurations" it says "no game configurations to run with" do step 1.5
* Double click "Create a Mod" under "Utilities" in SourcSDK
* Make sure that "Modify Half-Life 2 Single Player" or "Modify Half-Life 2 Multiplayer" is selected.
* When it asks you to enter the directory enter something along the lines of "C:\deleteme" with out the quotes
* When it asks for a mod name just call it "deleteme" again
* Hit "next", and let it run through
* Hit "next", and then hit "finish"

Step 2:
* You should now have a game selected under "Current Game"
* Under "Utilities" click "Edit Game Configurations"
* Hit "Add"
* Name it "iosoccer" with out the quotes
* Now hit "Browse" and navigate to you iosoccer(EX:steamapps\sourcemods\iosoccer) folder and select it (it might say "#Vgui_Sel.")
* Hit OK

Step 3:
* Select "Source Engine 2006" for "Engine Version"
* Now Change it right back to "Source Engine 2007"
* Select "iosoccer" for "Current Game"

Step 4:
* Only for people who had to do Step 1.5
* Go and delete the folder that was created in your C:\ drive (the one we named "deleteme")
* Go to your sourcemods folder and also delete the mod we just created called "deleteme"
* Click "Edit Game Configurations" again and select the mod named "deleteme" and remove it

### OPTION 2: Manual

Step 1:
* Go to c:\Program Files\Steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin
* Open GameConfig.txt.

_Tip: Make sure that if your Steam folder is not in C:\program files you will have to replace all of those directories with the correct ones for your machine._

It will look something like this:

> "Configs"

> {

>    "Games"

>    {

**If it does not have "Games {" add it**

Then copy and paste this text right below "Games {":

> "iossoccer"

>       {

>          "GameDir"      "c:\Program Files\Steam\steamapps\sourcemods\iossoccer"

>          "hammer"

>          {

>             "TextureFormat"      "5"

>             "MapFormat"      "4"

>             "DefaultTextureScale"      "0.250000"

>             "DefaultLightmapScale"      "16"

>             "DefaultSolidEntity"      "func_detail"

>             "GameExeDir"      "c:\program files\steam\steamapps\youremail@email.com\Source SDK Base 2007"

>             "MapDir"      "c:\Program Files\Steam\steamapps\sourcemods\sourcesdk_content\iossoccer\mapsrc"

>             "CordonTexture"      "tools\toolsskybox"

>             "MaterialExcludeCount"      "0"

>             "GameExe"      "c:\program files\steam\steamapps\youremail@email.com\Source SDK Base 2007\hl2.exe"

>             "BSP"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\vbsp.exe"

>             "Vis"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\vvis.exe"

>             "Light"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\vrad.exe"

>             "BSPDir"      "c:\Program Files\Steam\steamapps\sourcemods\iossoccer\maps"

>             "GameData0"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\base.fgd"

>          }

>       }

**When it's done, it should look like this:**

> "Configs"

> {

>    "Games"

>    {
>       

>       "iosoccer"

>       {

>          "GameDir"      "c:\Program Files\Steam\steamapps\sourcemods\iosoccer"

>          "hammer"

>          {

>             "TextureFormat"      "5"

>             "MapFormat"      "4"

>             "DefaultTextureScale"      "0.250000"

>             "DefaultLightmapScale"      "16"

>             "DefaultSolidEntity"      "func_detail"

>             "GameExeDir"      "c:\program files\steam\steamapps\youremail@email.com\Source SDK Base 2007"

>             "MapDir"      "c:\Program Files\Steam\steamapps\sourcemods\sourcesdk_content\iosoccer\mapsrc"

>             "CordonTexture"      "tools\toolsskybox"

>             "MaterialExcludeCount"      "0"

>             "GameExe"      "c:\program files\steam\steamapps\youremail@email.com\Source SDK Base 2007\hl2.exe"

>             "BSP"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\vbsp.exe"

>             "Vis"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\vvis.exe"

>             "Light"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\vrad.exe"

>             "BSPDir"      "c:\Program Files\Steam\steamapps\sourcemods\iosoccer\maps"

>             "GameData0"      "c:\program files\steam\steamapps\youremail@email.com\sourcesdk\bin\source2007\bin\base.fgd"

>          }

>       }

>    }

>    "SDKVersion"      "3"

> }

## Getting your skins from Photoshop to Model Viewer

So now you have Source SDK all set up, we just need to get your skin up so we can look at it in detail!
 
Now, if you launch Source SDK:
* Make Engine Version: "Source Engine 2007"
* Make Current Game: "iosoccer"

_This part of the tutorial contains a video from h0w on how to compile your kit from Photoshop to Model Viewer. This may seem long winded but after you've done it a couple of times, you breeze through it.:_

> My (somewhat outdated as of 23/4/13 will be updating soon) video tutorial on making, compiling kits with some tips that have made making kits much more enjoyable for me:

> http://youtu.be/4ITzXqNVNpU

> I made a mistake while talking about Teamcrest.tga, while saving the file as a tga make sure that it is 32bits/pixel not 24. The rest of the kit, players 1-11 and both sets of socks should be saved as 24bits/pixel.

**Updates from the video: **

* While in the SDK_content folder instead of creating the directory of ios/materialsrc/models/player/insertteamname make it: iossoccer/materialsrc/models/player/teams/insertteamname

* The name of the VTF you create should _not_ be outfield.vtf - instead, it should be called _kit.vtf_

**To look at your kit:**
 
* Copy the VTF's you just created from your teams folder in iosoccer directory and paste them into sourcemods\iosoccer\materials\models\player\default
* Edit kit.vm**t** so that $detailblendfactor is 0. Please edit this back when done or names and numbers in game will disappear
* Launch SourceSDK
* Set "Engine Version" to "Source Engine 2007"
* Set "Current Game" to "iosoccer"
* Double Click Model Viewer
* Click File>Load Model
* Find and open the "Player" folder
* Select "player.mdl" and hit open

You should now see your kit in all it's glory!