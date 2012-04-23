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
The power shot of previous IOS versions was replaced by a more flexible system.

You can adjust the strength of the power shot by moving the white strength line in the stamina bar up or down using either your `mouse wheel` or the number keys `1` to `5`. The strength line indicates the maximum amount of stamina which will be used for a power shot. The more stamina you sacrifice, the stronger the shot will be. If your strength line is higher than the amount of stamina you have left, the power shot will use up all of the remaining stamina and its strength will be proportional to the consumed amount.
To perform a power shot press `RMB`.

Pressing `MMB` will perform a power shot with a fixed strength, which is independent from the position of the white strength line. The amount of stamina used by this shot can be set with the console variable `cl_fixed_powershot_strength` using values between `0` and `100`. This shot is similar to the powershot in previous IOS versions, but should only be used in emergency situations where setting the strength manually might not be quick enough, e.g. to clear the ball with maximum strength.

## Ball Curving

You can curve the ball when shooting by holding one or two additional keys. Holding `A` curves the ball to the left, `D` to the right. Use `Q` for backspin and `E` for topspin. You can combine two curves.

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