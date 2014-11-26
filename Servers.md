# Intro

Hello IOS community,

To avoid players having problems without having any admin and SourceMod not being optimized to use for example the kits list I have decided to change the 'system' of servers and admin to optimize players able to use whenever needed. 

As of October 2014 there are 10 servers which are seperated in 4 parts.
Each part has different RCON passwords. Personal servers have all different RCON passwords.

**Personal:**<br>
Amsterdam #1 - 188.142.102.91:27016 (NextGen F.C.)<br>
Amsterdam #2 - 188.142.102.91:27029 (Grasswoofers)<br>
Amsterdam #3 - 188.142.102.91:27036 (NEUTRAL)**<br>
Amsterdam #4 - 188.142.102.91:27019 (Emile Heskeys Acad.)<br>

** = Due abuse with Server #3 of AllStars the server has been neutralized.

**Primary:**<br>
Amsterdam #5 - 94.75.192.199:27029<br>
Amsterdam #6 - 188.142.102.91:27131<br>

**Secondary:**<br>
London #1 - 77.246.174.116:27016<br>
Paris #1 - 195.154.172.83:27016<br>

**International:**<br>
Chicago #1 - 46.21.154.203:27029<br>
Los Angeles #1 - 23.89.140.234:27029<br>

**Let me be clear that any abuse with RCON will result in a ban.**

# Personal

Perhaps the biggest change is that there will be a server for every team. In this way all players in the team are able to do things with the server they 'have'. Mostly you have to ask the RCON password by your captain who I already give from the beginning.<br> All 4 personal servers have the same location so they hardly differ from each other.

# Primary

Servers from Amsterdam that are the default servers of IOSoccer. Mainly because network wise Amsterdam is the center of Europe.<br> League, Cup and other big event matches are being played here.

# Secondary

Servers outside Amsterdam but still in range. (under 100 latency from Amsterdam)<br> Mostly servers from London, Paris, Frankfurt, Madrid, Istanbul, Moscow or rest of Europe.

# International

Servers outside Europe. (over 100 latency from Amsterdam)<br> At the moment we only have Chicago and Los Angeles. New York City is likely the next one.

# Use of Admin

## Activate
First you have to active admin by typing `rcon_password [RCON]` in console.<br> So for example if the RCON password is 'romdi' you fill in `rcon_password romdi`.<br> After activation you **ALWAYS** have to start with `rcon` before making a command.

## Map change
Currently there is only 3 maps. ioss_7v7iran_v28, ioss_b2_stanga_v7 and ioss_training_b8.
By doing `changelevel [mapname]` the map will be loaded.

## Config
We have 3 sort of configs: match.cfg, street.cfg and training.cfg.<br> To activate them simply do `exec [cfg]`.

## Kits
Use `mp_teamkits` to check what list is available in the server.
After that you do `mp_teamkits [number] [number]` by selecting 2 kits.<br> The first number is obviously the home team in-game. **(SO NOT THE KITS)**

## Bench and kick
First type `users` to check the userid of a particular player. It's the 2nd number that you see. So if you see something like '3:69' the ID is 69. 

Follow that by doing either `benchid [userid]` or `kickid [userid]`.
For bench there is also a collective way to bench players. By doing `benchall 0` to bench everyone who is on the pitch. `benchall 1` benches all home team. `benchall 2` benches all away team.

## Player rotation
Type `sv_playerrotation_enabled 0-1` to enable or disable player rotation. 0 disables and 1 enables. Default is 0.

After that you put in `sv_playerrotation_minutes [minutes]` so for example in a 3v3 you mostly do `sv_playerrotation_minutes 30,60` so the players will rotate when minute 30:00 and 60:00 starts.

## Other useful commands
- `sv_restart -1 or [minutes]` for warm-up mode. -1 is unlimited unless autostartmatch is on.

- `sv_autostartmatch 0-1` to autostart the game when all players are on the pitch. This will only work when all the players are moving in a stretch of time. Notice that autostartmatch will work with all players -1 if singlekeeper is activated!

- `sv_singlekeeper 0-2` to activate singlekeeper. 0 will disable singlekeeper, 1 activates but does not block the empty keeper spot. 2 does block the empty keeper spot. Default is 0.

- `mp_pitchtexture 0-7` to change pitch texture. 0 and 1 are bright, 2 astro, 3 snow, 4 and 5 dark, 6 mud and 7 sand. Default is 0.

- `mp_botkeepers 0-1` to enable or disable botkeepers. 0 disables and 1 enables.

- `mp_maxplayers 1-11` the maximum amount of players on each side.

- `mp_offside 0-1` for offside. 0 disables and 1 enables offside. KA Soccer players can use this...

- `say` for chatting as console. Mostly known as 'Stadium Announcer'.

- `quit` to restart the server.

# Miscellaneous

## Player model scale
You can make your model look smaller of bigger by doing `mp_player_model_scale [userid] [size 1-255]`. Default size is 100.

To check what userid a player type in console `users` to check the userid of a particular player. It's the 2nd number that you see. So if you see something like '3:69' the ID is 69. 

## Props
First you have to activate to gain permission to use props by doing `sv_propcreation [userid] [allowed 0-1]` 0 is not allowed and 1 is allowed.

To check what userid a player type in console `users` to check the userid of a particular player. It's the 2nd number that you see. So if you see something like '3:69' the ID is 69. 

After you gave yourself or someone else permission you DO NOT use the RCON anymore but just type normally `createprop [1-4] [zoffset] [rotation]`.

The props are the following are: 1 cones, 2 thin wall, 3 wide wall, 4 tube.<br>
Zoffset is basically the height of the prop you are going to put. Most recommend zoffset for cones are +15 which makes it perfect on the ground.<br>
Rotation is to rotate the prop itself. Outside tubes there is not really a need to use rotation at all.<br>

For removing a prop you have to look at the selected prop you wish to remove and do the following command `deleteprop 1-4`. To delete all your props you do `deleteprop -1`.

Again for `createprop` and `deleteprop` there is **NO RCON** needed.

#All configs are fucked!!!
Simple, 2 options. Either do `exec shared_server.cfg` to rollback the original configs that are set or simply restart the server by doing `quit` and rejoin the server some seconds later.

#Questions, suggestions or critiques
pm `iranian24` on IRC or Steam ;)