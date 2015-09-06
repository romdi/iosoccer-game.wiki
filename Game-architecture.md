## Important classes

### CBall

The ball base class. Contains general ball code used during the match and during intermissions.

### CPlayerBall < CBall

- Inherits from CBall
- Used during warm-up and other intermissions
- One instance for every player on the field
- Place ball in front of the owning player on demand
- Ball cannon to launch last shot again

### CMatchBall < CBall

- Inherits from CBall
- Used while the game is live
- Singleton
- Handles ball state transitions (set pieces, keeper hand, goal)

### CSDKGameRules

- Controls the general game flow
- Singleton
- Handles game period transitions (first half, half-time, second half, extra time periods, penalty shootout)

### CSDKPlayer

- Controls server-side player entity