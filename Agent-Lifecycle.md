# Agent Lifecycle

This page documents Python-interface behavior that is not covered by the general RLBot v5 wiki or `RLBot/python-example`.

## Construction

`Bot`, `Script`, and `Hivemind` use the same constructor signature:

```python
def __init__(self, default_agent_id: str | None = None): ...
```

The agent ID comes from `RLBOT_AGENT_ID` when it is set.
Otherwise, the constructor uses `default_agent_id`.
When neither value exists, the agent logs a critical error and exits with status 1.

Do not use values that depend on the match in `__init__`.
The server has not sent `match_config`, `field_info`, or player mappings at this point.
Use `initialize` for that work.

## `initialize`

`initialize` runs after the agent receives its match configuration and field info.
`Bot` and `Hivemind` also wait for their player mapping.
The data required for the agent type is ready before this method runs.

For `Bot`, these values are ready:

- `self.team`
- `self.index`
- `self.name`
- `self.player_id`
- `self.match_config`
- `self.field_info`
- `self.ball_prediction`

For `Script`, these values are ready:

- `self.index`
- `self.name`
- `self.match_config`
- `self.field_info`
- `self.ball_prediction`

For `Hivemind`, these values are ready:

- `self.team`
- `self.indices`
- `self.names`
- `self.player_ids`
- `self.loggers`
- `self.match_config`
- `self.field_info`
- `self.ball_prediction`

After `initialize` returns, the agent sends `InitComplete`.
When `wait_for_agents` is `True`, the server does not start the match until all agents send `InitComplete`.

If `initialize` raises an exception, the agent logs a critical error, prints the traceback, and exits with status 1.

## `run`

```python
def run(
    self,
    *,
    wants_match_communications: bool = True,
    wants_ball_predictions: bool = True,
): ...
```

`run` blocks until the connection closes.
It connects to the server from `RLBOT_SERVER_IP` and `RLBOT_SERVER_PORT`.
Set `wants_match_communications=False` or `wants_ball_predictions=False` when the agent does not use those packets.

`retire` runs in a `finally` block after `run` stops.

## Per-packet error handling

Exceptions from `get_output`, `handle_packet`, and `get_outputs` do not stop the agent process.
The agent logs the exception, prints the traceback, and continues with later packets.
For `Bot` and `Script`, an open render group is ended after the error.

## `retire`

```python
def retire(self): ...
```

`retire` runs when the agent shuts down.
The default method does nothing.
Override it to release files, threads, or other resources.

## `set_loadout`

```python
# Bot
def set_loadout(self, loadout: PlayerLoadout, index: int | None = None): ...

# Script and Hivemind
def set_loadout(self, loadout: PlayerLoadout, index: int): ...
```

For `Bot`, `index=None` uses `self.index`.
`Script` and `Hivemind` require an explicit `index`.

For `Bot` and `Hivemind`, call `set_loadout` inside `initialize` to choose or generate the loadout for the match.
Outside `initialize`, the call does nothing unless state setting is enabled.
When state setting is enabled, the car respawns with the new loadout.

For `Script`, the call is ignored when state setting is disabled.

## Class-specific behavior

- `Bot.get_output(packet) -> ControllerState` returns the controls for `self.index`.
- `Script.handle_packet(packet) -> None` handles packet data without returning controls.
- `Hivemind.get_outputs(packet) -> dict[int, ControllerState]` returns controls for multiple car indices.
- `Hivemind.send_match_comm` takes `index` first.
- `Script.update_rendering_status` defaults `is_bot` to `False`. `Bot` and `Hivemind` default it to `True`.
- `Bot.player_id` matches `PlayerConfiguration.player_id` in `match_config`. `Bot.index` matches the player's position in `packet.players`.
- For scripts, `self.index` is the position in `match_config.script_configurations`. Match comms from scripts use `team == 2`.
