## Usage

The basic call takes this form:

```python
# ...

self.set_game_state_parts()

# ...
```

You can call it from anywhere in `Bot`, `Script`, `Hivemind`, or `MatchManager`.
The call above does nothing because it specifies no changes.

You can specify parts of your desired game state like this:

```python
import math

from rlbot.flat import (
    DesiredBallState,
    DesiredCarState,
    DesiredMatchInfo,
    DesiredPhysics,
    RotatorPartial,
    Vector3Partial,
)

car_state = DesiredCarState(
    boost_amount=87,
    physics=DesiredPhysics(
        velocity=Vector3Partial(z=500),
        rotation=RotatorPartial(math.pi / 2, 0, 0),
        angular_velocity=Vector3Partial(0, 0, 0),
    ),
)

ball_state = DesiredBallState(
    DesiredPhysics(location=Vector3Partial(0, 0, None))
)

match_info = DesiredMatchInfo(world_gravity_z=700, game_speed=0.8)

self.set_game_state_parts(
    balls={0: ball_state},
    cars={self.index: car_state},
    match_info=match_info,
)
```

With the above code:

- The bot will fling itself upward with its front pointed to the ceiling.
- The ball will warp to the middle of the field but without altering its z position.
- The world gravity will act weakly upwards. Note: setting gravity to 0 resets gravity to the default value. To disable gravity, set it to a very small value like 0.0000001.
- The game's speed will be reduced to 80% of the normal speed.

A `None` means that the property will not be changed. For example, in the above example the ball's X and Y locations will be set to 0, but the Z will be untouched.

**Warning:** Setting gravity and game speed every frame will likely cause your game to lag! It is strongly recommended you only set them when required (e.g. only at the start of the game).

## Definition of `set_game_state_parts`

Sets the game to the desired state.
Through this it is possible to manipulate the position, velocity, and rotations of cars and balls, and more.

```python
def set_game_state_parts(
    self,
    balls: dict[int, DesiredBallState] | None = None,
    cars: dict[int, DesiredCarState] | None = None,
    match_info: DesiredMatchInfo | None = None,
): ...
```

- `balls`: A mapping of the ball index to the state that the specified ball should take.
- `cars`: A mapping of the car index to the state that the specified car should take.
- `match_info`: Allows values like the game speed and gravity to be changed.

## Full game state

`set_game_state_parts` is a convenience wrapper around `set_game_state`.
You can send a full `DesiredGameState` instead:

```python
from rlbot.flat import DesiredCarState, DesiredGameState

car_states = [DesiredCarState() for _ in range(self.index + 1)]
car_states[self.index] = car_state

self.set_game_state(
    DesiredGameState(
        ball_states=[ball_state],
        car_states=car_states,
        match_info=match_info,
    )
)
```

List positions in `ball_states` and `car_states` correspond to ball and car indices.

```python
def set_game_state(self, game_state: DesiredGameState): ...
```

The v4 `GameState`, `BallState`, `CarState`, `Physics`, and `GameInfoState` helper classes are removed.
Use the `flat` classes directly.
`DesiredGameState` contains only `ball_states`, `car_states`, and `match_info`.
`DesiredCarState` contains only `physics` and `boost_amount`.

## Console commands

Console commands are no longer part of the game state.
Use `send_console_command` instead:

```python
self.send_console_command("Pause")
```

`send_console_command` accepts a `str` or a `flat.ConsoleCommand`.
See [this wiki page](https://wiki.rlbot.org/v5/framework/console-commands/) for more info and a list of commands.
