## General rules according to FIFA laws

You are offside when the attacking player is closer to the goal line than the last two opponent players (including the goalkeeper) and the ball.

Not offside position when :

- Ball between you and goal line
- At least two opponents between (or even) with you and the goal line
- On your own half

Not offside sanction when:

- Not in active play when teammate touches ball
- Directly receive a throw in, corner kick or goal kick
- However you can be still called offside when:

Interfering with play
Interfering with opponent
Gaining an advantage by being in that situation

## Implementation in IOSoccer

A player's passive offside turns into active offside if all of the following conditions are true:
- The ball is moving slower than x units per second into any direction
- The ball's vertical position is lower than x units from the ground
- The player's horizontal distance to the ball is less than x units

There is a stricter check for players who try to block an opponent keeper's movement or line of sight in the opponent's penalty box. Offside is called if all the following conditions are true:
- The player is inside the field of play (as opposed to behind the opponent's goal line)
- The player's horizontal distance to the opponent's goal center is less than x units
- The player's horizontal distance to the keeper is less than x units (to avoid offside calls when the keeper not near his goal)
- The player's horizontal distance to the ball is less than x units