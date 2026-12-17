# Python Config API

The `rlbot.config` module loads RLBot TOML files from Python.
The functions return flatbuffer objects. They do not start a match.

```python
from pathlib import Path

from rlbot.config import load_match_config

match_config = load_match_config(Path("match.toml"))
```

Relative paths resolve from the directory of the config file that contains the path.
Invalid TOML, wrong value types, invalid enum names, invalid team values, and empty values where the loader requires a value raise `ConfigParsingException`.

```python
from rlbot.config import ConfigParsingException, load_match_config

try:
    match_config = load_match_config("match.toml")
except ConfigParsingException as error:
    print(error)
```

## `load_match_config`

```python
def load_match_config(config_path: Path | str) -> MatchConfiguration: ...
```

Loads a match config TOML file and returns a `MatchConfiguration`.
The loader reads `[rlbot]`, `[match]`, `[mutators]`, `[[cars]]`, and `[[scripts]]`.
It builds the `player_configurations` and `script_configurations` lists.
The `auto_start` value on each `[[cars]]` and `[[scripts]]` entry clears `run_command` when it is `False`.

## `load_player_config`

```python
def load_player_config(
    path: Path | str,
    team: int,
    name_override: str | None = None,
    loadout_override: Path | str | None = None,
    auto_start: bool = True,
) -> PlayerConfiguration: ...
```

Loads a bot config TOML file and returns a `PlayerConfiguration` with a `CustomBot` variety.

- `team` is `0` for blue or `1` for orange.
- `name_override` replaces `[settings].name`.
- `loadout_override` replaces `[settings].loadout_file`. An empty string suppresses the loadout.
- `auto_start` set to `False` clears `run_command`.
- `[settings].root_dir` resolves relative to the bot config file.
- `[settings].environment` becomes the `environment` list.

## `load_psyonix_config`

```python
def load_psyonix_config(
    team: int,
    skill_level: PsyonixSkill,
    name_override: str | None = None,
    loadout_override: Path | str | None = None,
    path: Path | str | None = None,
) -> PlayerConfiguration: ...
```

Returns a `PlayerConfiguration` with a `PsyonixBot` variety.
Without `path`, the function uses `skill_level` directly.
With `path`, the function reads the skill, name, and loadout from the linked TOML file.
The overrides replace the values from that file.

## `get_human`

```python
def get_human(team: int) -> PlayerConfiguration: ...
```

Returns a `PlayerConfiguration` with a `Human` variety.

## `load_script_config`

```python
def load_script_config(
    path: Path | str,
    auto_start: bool = True,
) -> ScriptConfiguration: ...
```

Loads a script config TOML file and returns a `ScriptConfiguration`.
`auto_start` set to `False` clears `run_command`.
`[settings].root_dir` resolves relative to the script config file.

## `load_player_loadout`

```python
def load_player_loadout(path: Path | str, team: int) -> PlayerLoadout: ...
```

Loads a loadout TOML file and returns a `PlayerLoadout`.
`team` must be `0` for blue or `1` for orange. Other values raise `ConfigParsingException`.
The loader reads the `blue_loadout` or `orange_loadout` table and its `paint` table.
