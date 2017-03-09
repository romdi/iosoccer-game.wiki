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

Template: [8v8_template.vmf](https://drive.google.com/file/d/0B5gkxVYa-FHONUVjenJ0dlVBSGM/view?usp=sharing)

## Map Sizes

We recommend that the length / width scale should be around 1.55.
Lets say if you want to make a map with 2800 length. The ideal width would be 1800. (2800 / 1800 = 1.56)

### 3v3
Prefix: **3v3_**

Dimensions: **2800 units longs, 2100 units wide**

### 4v4
Prefix: **4v4_**

Dimensions: **3200 units long, 2300 units wide**

### 5v5
Prefix: **4v4_**

Dimensions: **3600 units long, 2500 units wide**

### 6v6
Prefix: **4v4_**

Dimensions: **4000 units long, 2700 units wide**

### 7v7
Prefix: **7v7_**

Dimensions: **4400 units long, 2900 units wide**

### 8v8
Prefix: **8v8_**

Dimensions: **4800 units long, 3100 units wide**

### 9v9
Prefix: **9v9_**

Dimensions: **5200 units long, 3300 units wide**

### 10v10
Prefix: **10v10_**

Dimensions: **5600 units long, 3500 units wide**

### 11v11
Prefix: **11v11_**

Dimensions: **6000 units long, 3700 units wide**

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