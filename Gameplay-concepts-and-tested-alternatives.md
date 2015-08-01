## Ball contact

**The player can touch the ball in a capsule shaped area around him when standing upright.**

Tested alternatives:

- Capsule shifted forward towards the player look direction
    - 👍 Bigger reach forward to make it easier for defenders to take the ball from attackers
    - 👎 Difficult to dribble when the ball is behind the player

- Cylinder shape
    - 👎 Allows the ball to rest on the head and the player to stand on the ball

- Pac-Man shape
    - 👍 Gap in the back makes dribbling with the ball behind impossible (more realistic)
    - 👎 Gap in the back makes dribbling with the ball behind impossible (less convenient)

- Rectangular shape
    - 👎 Bigger reach at the corners than at the sides

## Ball curling

**The player can curl the ball sideways by a fixed amount by shooting while holding `move left` or `move right`. He cannot put a backspin or topspin on the ball on demand.**

Tested alternatives:

- Golf game style curling by using the mouse to move an indicator on a ball graphic to set the foot/ball collision point
    - 👍 Allows very precise curl adjustment
    - 👍 Unnecessary degree of curl precision for the game
    - 👎 The mouse must be hijacked to position the indicator, so the player camera is locked during this
    - 👎 Not compatible with `normal shot` as there's no time to position the indicator
    - 👎 Ill-suited for fast-paced situations as it takes too long to position the indicator correctly
    - 👎 Mechanic too complex in general and deviates from the other game mechanics too much

- Allow players to perform backspin and topspin by holding specific keys while shooting
    - 👍 Better realism and flexibility
    - 👎 The vertical camera angle has to be taken into consideration to weaken or strengthen the spin to prevent unrealistic curling
    - 👎 Players abused the system by using backspin on almost every shot to increase the distance

- Automatic backspin and topspin application depending on the vertical shot angle
    - 👍 Better realism
    - 👎 More difficult for players to predict the ball trajectory

## Ball speed

**There are two basic shot types in the game: The `dribble shot` is instant, low strength and optimized for high precision dribbling moves. The player can either hold or repeatedly tap the dribble shot button to perform a dribble shot. The `charged shot` requires the player to hold the charged shot button for a duration proportional to the desired shot strength. The charged shot won't be performed until the player releases the charged shot button.**

Tested alternatives:

- Make strong shots consume sprint stamina when performed and disable them if not enough stamina is available
    - 👎 Discourages team-oriented passing and leads to more solo runs as shots are costly

- Add a `pass shot` button to let the game calculate the direction and speed for the shot to reach the nearest teammate
    - 👍 Easy way for new players to pass the ball around
    - 👎 Deviates too much from the game philosophy to give players full control over shots
    - 👎 Encourages blindly holding the pass shot button to get rid of the ball

- Use a strong fixed strength `power shot` instead of the charged shot
    - 👍 Easy way for new players to quickly perform a strong shot or pass
    - 👎 Severely limits the shooting and passing options for players as the power shot strength has to be suitable for all situations

- Offer the power shot in addition to the dribble shot and charged shot.
    - 👍 Easy way for new players to quickly perform a strong shot or pass
    - 👎 Charged shot can already cover the shot strength power shot offers
    - 👎 Players will use charged shot in almost all instances, unless the shot strength they want exactly matches the power shot strength
    - 👎 The Extra button is usually the mouse wheel button which is inconvenient to use on some mice

- Use power shot, but increase the strength when holding the `sprint` button
    - 👍 Offers an additional strength step
    - 👎 Still limits the strength control too much
    - 👎 Players are required to time they sprint usage depending on the shot strength they want