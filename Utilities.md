# Utilities

## `rlbot.flat`

`rlbot.flat` re-exports the generated `rlbot_flatbuffers` types.

```python
from rlbot import flat
from rlbot.flat import ControllerState, DesiredMatchInfo, GamePacket

controller = flat.ControllerState()
packet = flat.GamePacket()
```

Flatbuffer classes support:

- Field access and keyword construction.
- `pack()` to serialize a message.
- `unpack(data)` to deserialize a message.
- Python `match` pattern matching for union fields.

Example with the `BallInfo.shape` union:

```python
from rlbot import flat

match packet.balls[0].shape:
    case flat.SphereShape(diameter=diameter):
        radius = diameter / 2
    case flat.CylinderShape(diameter=diameter):
        radius = diameter / 2
    case flat.BoxShape(length=length):
        radius = length / 2
```

The schema for these types is in `RLBot/flatbuffers-schema`.
See [Game Data](https://wiki.rlbot.org/v5/botmaking/game-data/) for the field descriptions.

## Map helpers

`rlbot.utils.maps` contains Python helpers for map names.

```python
import random

from rlbot.utils.maps import GAME_MAP_TO_UPK, STANDARD_MAPS

random_map = random.choice(STANDARD_MAPS)
game_map_upk = GAME_MAP_TO_UPK[random_map]
```

- `GAME_MAP_TO_UPK` maps a display map name to a UPK file name.
- `STANDARD_MAPS` lists standard map names that are valid keys in `GAME_MAP_TO_UPK`.

Use `game_map_upk` in a match configuration or in `MatchConfiguration`.

## Logging

`rlbot.utils.logging` configures the agent logger.

```python
from rlbot.utils.logging import get_logger

logger = get_logger("my_module")
logger.info("Starting helper")
```

Set `RLBOT_LOG_LEVEL` before `rlbot` is imported to change the log level.
Valid values are `debug`, `info`, `warn`, `error`, and `critical`.
The default level is `info`.

`Bot` and `Script` expose `self.logger`.
After initialization, the logger name is the bot or script name.
`Hivemind` exposes `self.loggers`, one logger for each controlled bot.
