## Joining a match
After joining a server press `TAB` to open the match menu.
There is a short delay between switching positions, to prevent players from abusing it.
You can take a bot keeper's position by clicking on his name in the team menu.

## Moving
Run with the `WASD` keys.
Walk by holding `C` while running.
You can sprint by holding `SHIFT` while running forward.
Press `SPACE` to jump and `CTRL` to slide tackle.
Your stamina bar can be seen on the bottom right of the screen. Sprinting use up stamina.
Stamina will automatically recover when running, walking or standing still.

## Dribbling
Hold and tap `LMB` to dribble with the ball. Move the mouse to change the direction the ball is traveling.

## Shooting
`RMB` is the charged powershot. Hold the button to charge up your shot. When you release it, it will perform a shot. Your model has to be close to the ball. Else it will not perform a shot.

## Headers

When the ball is near your player's head and you hold one of the shot buttons, the player will perform a header. Power headers with `RMB` are stronger than regular ones. Your player's move direction and speed is the biggest factor in controlling where the ball will go.

## Ball Curving

You can curve the ball when shooting or heading by holding one or two additional keys. Holding `A` curves the ball to the right, `D` to the left.

## Special Moves

To do a volley shot, press release `RMB` charge when the ball is at hip height.

Diving headers can be performed in the opponent's penalty box by holding `RMB` without jumping when the ball is at head height.

Slide tackles can be performed by holding `CTRL` and one of the shot buttons. A higher player speed results in a stronger shot when hitting the ball while sliding. If you hit a player instead of the ball, a foul will be given, resulting in a yellow card for you.

## Goalkeeping

Outside his penalty box, a goal keeper has the same moves as a field player.

Inside the box, keepers can dive left, right, forward by holding the respectively keys and pressing `SPACE`.

By holding a shot button at the same time, the keeper will try to catch an approaching ball. The ball can only be caught if it's under a certain speed threshold. Balls which are too fast, but can still be reached by the keeper, will be deflected in the direction the keeper is looking, at a slightly reduced speed. 

You can dive forward to grab the earlier than the opponent's player by using `W` + `CTRL`.
Also you can dive backwards by using `S` + `CTRL`. When diving backwards on a lob ball, the keeper will try to punch it over the cross bar instead.

If the ball comes directly to you at chest height, just hold a shot button to catch or deflect it.

To pick up balls from the ground, hold a shot button while looking down. A high ball speed might prevent you from picking it up.

- Diving
 
Side dive = LMB + A/D + SPACE
Front dive = LMB + W + SPACE
Backward dive = LMB + S + SPACE
 
M1 is the first button you must hold.
 
- Jumping
 
Side = A/D + SPACE + LMB
Front = W + SPACE + LMB
Backward = S + SPACE + LMB
 
You have to hold LMB as the last.
 
- Rebounding
 
You control your rebound with the free camera angle. First you dive and during your dive you move the camera where you want the ball to go in case it punches. The model movement has 0 effect on rebounds.
It might very difficult in begin because you have to do it in a quick fashion but it is possible once you get used to it.
 
- Dynamic diving system
 
If you move a direction for at least 0.5 seconds and decide to dive at the same direction you were moving, your divespeed will increase.
The opposite is that when you move for example left for at least 0.5 seconds and suddenly dive right, your divespeed will be lowered.
If you stand still, then the default divespeed will count.
 
- 'One on One' system
 
Hold ALT which gives you an addition of +10 standing reach but reduces your speed to walking.
You can not dive or jump while holding ALT, so you must switch quick. This only works in the penalty box.
## Move camera without your model moving.

Type `bind E +reload` into the console. While you dribble you can press `E` when you want to look at other directions to find your teammates.

## Gameplay during intermissions

During warm up, half-times, cool down and other breaks, you can create your own ball for practicing.

Type `bind G createplayerball` into the console, then press `G` every time you want your ball to appear in front of you. 

Type `bind F shootplayerball` into the console, shoot with your own ball and right after press `F` anytime you want to replay your shot. You can use this for training.

When the intermission is over, all player balls are removed.