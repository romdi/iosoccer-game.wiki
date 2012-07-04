## Glossary

`LMB = Left Mouse Button`,
`RMB = Right Mouse Button`,
`MMB = Middle Mouse Button`

## Joining a match
After joining a server press `TAB` to open the match menu.
There is a short delay between switching positions, to prevent players from abusing it.
You can take a bot keeper's position by clicking on his name in the team menu.

## Moving
Run with the `WASD` keys.
Walk by holding `C` while running.
You can sprint by holding `SHIFT` while running forward. Sprinting sideways or backwards is not possible.
Press `SPACE` to jump and `CTRL` to slide tackle.
Your stamina bar can be seen on the bottom right of the screen. Sprinting, jumping, sliding and shooting use up stamina.
Stamina will automatically recover when running, walking or standing still. Standing still recovers most stamina per second, followed by walking and running.

## Dribbling
Hold `LMB` to dribble with the ball. Move the mouse to change the direction the ball is traveling.

## Shooting
Use `LMB` for short passes, since it doesn't use up stamina. `RMB` is the fixed powershot. Shots are performed with a fixed strength, similar to IOS B1. For a variable strength powershot, use the mouse wheel to set the strength. You can see the powershot bar moving on the bottom right on the stamina bar. Use `MMB` to perform a variable powershot.

## Ball Curving

You can curve the ball when shooting by holding one or two additional keys. Holding `A` curves the ball to the left, `D` to the right. Use `Q` for backspin and `E` for topspin. You can combine two curves.

If you prefer a toggle instead of holding down the buttons, type `bind Q toggle_backspin` and `bind E toggle_topspin` into the console. To get the old way back use `bind Q +backspin` and `bind E +topspin`.

## Headers

When the ball is near your player's head and you hold one of the shot buttons, the player will perform a header. Power headers with `RMB` are stronger than regular ones. Your player's move direction and speed is the biggest factor in controlling where the ball will go.

## Special Moves

To do a volley shot, press `SPACE` and `RMB` when the ball is at hip height.

Diving headers can be performed in the opponent's penalty box by holding `RMB` when the ball is at head height.

Slide tackles can be performed by holding `CTRL` and one of the shot buttons. A higher player speed results in a stronger shot when hitting the ball while sliding. If you hit a player instead of the ball, a foul will be given, resulting in a yellow card for you.

## Goalkeeping

Outside his penalty box, a goal keeper has the same moves as a field player.

Inside the box, keepers can dive left, right, forward and backward by holding the respective movement key and pressing `SPACE`.

By holding a shot button at the same time, the keeper will try to catch an approaching ball. The ball can only be caught if it's under a certain speed threshold. Balls which are too fast, but can still be reached by the keeper, will be deflected in the direction the keeper is looking, at a slightly reduced speed. When diving backwards on a lob ball, the keeper will try to punch it over the cross bar instead.

If the ball comes directly to you at chest height, just hold a shot button to catch or deflect it.

To pick up balls from the ground, hold a shot button while looking down. A high ball speed might prevent you from picking it up.

## Gameplay during intermissions

During warm up, half-times, cool down and other breaks, you can create your own ball for practicing.

Type `bind G createplayerball` into the console, then press `G` every time you want your ball to appear in front of you. 

When the intermission is over, all player balls are removed.

Note that keepers can only deflect, not catch balls during intermissions.