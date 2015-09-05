## General rules according to FIFA laws

The referee allows play to continue when the team against which an offence has been committed will benefit from such an advantage and penalizes the original offence if the anticipated advantage does not ensue at that time.

## Implementation in IOSoccer

Fouls always result in advantage calls. Directly after a foul, the closest player to the ball will often be the sliding offender on the ground. Due to that there is a grace period of one second after fouls, during which no checks are performed. After the grace period, the game monitors ball possession for x seconds to judge whether the fouled team benefits from the advantage call or not.

1. Foul call
2. 1 second grace period
3. x seconds continuous possession checks

Advantage ends, resulting in free-kick for the fouled team if one of the following conditions is true
- Opponent team is in ball possession
- Ball goes out to throw-in

Advantage ends, resulting in normal gameplay continuation if one of the following conditions is true
- Advantage duration expires with the fouled team in ball possession
- Goal scoring attempt by the fouled team (keeper save, post hit, miss)

Consecutive advantages override each other. This means that if the home team fouls the away team and the away team in return fouls the home team during their advantage, their advantage right is revoked and transferred to the home team. In other words, a team loses its advantage right when committing a foul on their own. This can in theory result in the advantage right switching sides multiple times in a row, albeit unlikely to happen frequently in matches.

Advantage checks after fouls which would result in penalty kicks are handled differently. In these situations a penalty kick is always awarded after the advantage duration has expired, unless a goal has been scored by the fouled team. If another foul occurs during the penalty kick advantage, the penalty kick is awarded instantly even if the foul was committed by the team that has the advantage.