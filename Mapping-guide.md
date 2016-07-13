# DO NOT USE SOURCE SDK
Valve stopped using Source SDK after the 2009 engine. We will setup Hammer for the 2013 engine which we do not need Source SDK anymore.

## How to setup

##### 1. Go to Steam Library > Tools and download `Source SDK Base 2013 Multiplayer`
Singleplayer could work too but I tried it with Multiplayer so we roll with that!

##### 2. Go to $SteamDir\steamapps\common\Source SDK Base 2013 Multiplayer\bin and open `hammer.exe`. 
You better pin that file because you will need it everytime.

##### 3. Select `Half-Life 2: Deathmatch'` as game configuration to use.
Till someone knows how to stop getting that message everytime you open hammer. You have to get used to it.

##### 4. Select Tools > Options and put your settings like this:
You can download the ios.fgd at [iosoccer.fgd](https://drive.google.com/file/d/0B7WcU1X8aDdlX3lONzBuRXZQb3M/view?usp=sharing) or copy from the IOSoccer directory ($SteamDir\steamapps\sourcemods\iosoccer) and move it to `$SteamDir\steamapps\common\Source SDK Base 2013 Multiplayer\bin`.

Note: 'Gamedata files' are basically fgd files. You will need to add `ios.fgd`.

![](https://i.gyazo.com/b64536ea7d445de62b6384f4e0bdd594.png)

##### 5. Copy all the materials and models folders from IOSoccer to `$SteamDirSteam\steamapps\common\Source SDK Base 2013 Multiplayer\hl2mp`
Restart hammer after you done that.

You should be ready to go now!

## Map Sizes

There are 3 official field sizes in IOSoccer. If you want your stadium to be used in official competitions, the field needs to have the exact dimensions listed below. The dimensions are standardized to make it easier for players to get a feeling for the field, so please try to adhere to them whenever possible.

### Default
Prefix: **NONE** (will be clear soon)

Player per side: **8v8**

Dimensions: **4800 units long, 3100 units wide**

Template: [ios_template.vmf](https://drive.google.com/file/d/0B5gkxVYa-FHORlRaYm8tRVlqQWM/view?usp=sharing)

### Small
Prefix: **small_**

Players per side: **3v3, 4v4, 5v5**

Dimensions: **3200 units long, 2050 units wide**

Template: **[small_template.vmf](https://drive.google.com/file/d/0B7WcU1X8aDdlbVpRSUZVUnNmLUU/view?usp=sharing)**

### Medium
Prefix: **medium_**

Players per side: **6v6, 7v7, 8v8**

Dimensions: **4500 units long, 2900 units wide**

Template: **[medium_template.vmf](https://drive.google.com/file/d/0B7WcU1X8aDdlVkpDRlBnNnJIWGM/view?usp=sharing)**

### Large
Prefix: **large_**

Players per side: **9v9, 10v10, 11v11**

Dimensions: **5200 units long, 3350 units wide**

Template: **[large_template.vmf](https://drive.google.com/file/d/0B7WcU1X8aDdlQklFT0RaOXpaZXM/view?usp=sharing)**

### Training
Prefix: **training_**

Use this prefix for custom training maps that can be used to practice the game.

Maps can also include mini-games like tennis or anything else that involves the ball.

### Other
Prefix: **other_**

Use this prefix for custom maps that don't fit in any of the above categories.

Can be for normal custom-sized maps or maps made for fun-modes like surfing.

## Hammer .fgd file

[iosoccer.fgd](https://drive.google.com/file/d/0B7WcU1X8aDdlX3lONzBuRXZQb3M/view?usp=sharing)

## General Notes

* For a different size, we recommend that the length / width scale should be around 1.55
* Use SDK 2013's Hammer as it has more features
* All stadiums can optionally have toggleable walls to turn them into indoor-like fields