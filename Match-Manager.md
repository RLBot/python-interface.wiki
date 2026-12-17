# MatchManager

`MatchManager` starts and stops RLBot matches from Python.
See `RLBot/python-example` for the basic `start_match` and `stop_match` flow.
This page documents the remaining API.

```python
from pathlib import Path

from rlbot.managers import MatchManager

with MatchManager() as manager:
    manager.start_match(Path("match.toml"))
```

## Constructor

```python
def __init__(self, rlbot_server_path: Path | None = None): ...
```

- `rlbot_server_path` is the path to the RLBotServer executable or its directory.
- When it is `None`, the manager checks for an already running server, then the current directory. On Windows, it also checks the default install location at `%LOCALAPPDATA%/RLBot5/bin/RLBotServer.exe`.
- The manager stores the latest packet in `self.packet`.

`MatchManager` is a context manager.
`__exit__` calls `disconnect()`.
It does not call `stop_match()` or `shut_down()`.

## `ensure_server_started`

```python
def ensure_server_started(self): ...
```

Starts RLBotServer if it is not already running.
Raises `FileNotFoundError` or `PermissionError` if the executable cannot be found or executed.

## `connect`

```python
def connect(
    self,
    *,
    wants_match_communications: bool,
    wants_ball_predictions: bool,
    close_between_matches: bool = True,
    rlbot_server_ip: str = RLBOT_SERVER_IP,
    rlbot_server_port: int | None = None,
): ...
```

Connects this process to RLBotServer.

- `wants_match_communications` enables match comms for this connection.
- `wants_ball_predictions` enables ball prediction packets for this connection.
- `close_between_matches` closes this connection when RLBot sends a start or stop command.
- `rlbot_server_ip` and `rlbot_server_port` override the default server address.
- When `rlbot_server_port` is `None`, the manager uses `self.rlbot_server_port`.

## `run`

```python
def run(self, *, background_thread: bool = False): ...
```

Handles incoming messages until the connection closes.
Set `background_thread=True` to process messages on a background thread.

## `connect_and_run`

```python
def connect_and_run(
    self,
    *,
    wants_match_communications: bool,
    wants_ball_predictions: bool,
    close_between_matches: bool = True,
    rlbot_server_ip: str = RLBOT_SERVER_IP,
    rlbot_server_port: int | None = None,
    background_thread: bool = False,
): ...
```

Calls `connect(...)` and then `run(...)`.

## `start_match`

```python
def start_match(
    self,
    config: Path | MatchConfiguration,
    wait_for_start: bool = True,
    ensure_server_started: bool = True,
): ...
```

Starts a match from a match config path or a `MatchConfiguration`.

- `ensure_server_started` calls `ensure_server_started()` before starting the match.
- When no connection exists, the manager connects with match comms and ball predictions disabled and `close_between_matches=False`. It runs message handling on a background thread.
- The manager sends `InitComplete` once.
- `wait_for_start` waits for the first packet with a phase other than `Inactive` or `Ended`.

Call `connect(...)` first if this process also needs match comms or ball predictions.

## `wait_for_first_packet`

```python
def wait_for_first_packet(self): ...
```

Blocks until `self.packet` exists and `packet.match_info.match_phase` is not `Inactive` or `Ended`.

## `stop_match`

```python
def stop_match(self): ...
```

Clears `self.packet` and sends a stop command.
The RLBotServer process stays running.

## `disconnect`

```python
def disconnect(self): ...
```

Sends a disconnect request and waits up to 5 seconds.
The RLBotServer process stays running.

## `shut_down`

```python
def shut_down(self, use_force_if_necessary: bool = True): ...
```

Shuts down the RLBotServer process.
The manager first sends a clean shutdown request.
When `use_force_if_necessary` is `True`, the manager terminates and then kills the server process if it does not exit.

## Game state and console commands

`MatchManager` also provides these methods:

```python
def send_console_command(self, cmd: str | ConsoleCommand): ...
def set_game_state(self, game_state: DesiredGameState): ...
def set_game_state_parts(
    self,
    balls: dict[int, DesiredBallState] | None = None,
    cars: dict[int, DesiredCarState] | None = None,
    match_info: DesiredMatchInfo | None = None,
): ...
```

See [Manipulating Game State](https://github.com/RLBot/python-interface/wiki/Manipulating-Game-State) for state-setting examples.
