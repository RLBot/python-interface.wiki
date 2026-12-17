Legend: ✨=new, 🛠=reworked/changed, ⛔=removed

## Python interface beta 48 to beta 49

- ⛔ Deprecated `spawn_id` properties have been removed - see the [RLBot v5.beta.6 to v5.beta.7 migration guide](#rlbot-v5beta6-to-v5beta7)
- 🛠 Type unions like `CollisionShape` and `PlayerClass` have been collapsed into their parent classes

  - Example with `BallInfo`:
    
    The type of `shape` used to be `CollisionShape`, and its type is now `BoxShape | CylinderShape | SphereShape`.

    Beta 48:

    ```python
    def handle_packet(self, packet: flat.GamePacket):
        print(packet.balls[0].shape.item)
    ```

    Beta 49:

    ```python
    def handle_packet(self, packet: flat.GamePacket):
        print(packet.balls[0].shape)
    ```

- 🛠 Class variables with the type `Float` are now directly `float | None`
  - Example with `DesiredMatchInfo`:

    Beta 48:

    ```python
    match_info = flat.DesiredMatchInfo()
    match_info.world_gravity_z = flat.Float(-650)
    match_info.game_speed.val += 1
    ```

    Beta 49:

    ```python
    match_info = flat.DesiredMatchInfo()
    match_info.world_gravity_z = -650
    match_info.game_speed += 1
    ```

## RLBot v5.beta.6 to v5.beta.7

- 🛠 `GameMode`
  - 🛠 Renamed `GameMode.Soccer` to `GameMode.Soccar`
  - 🛠 Renamed `GameMode.Hockey` to `GameMode.Snowday`
- 🛠 `Bot`
  - 🛠 Renamed `spawn_id` to `player_id`
- 🛠 `Hivemind`
  - 🛠 Renamed `spawn_ids` to `player_ids`
- 🛠 `Script`
  - The `spawn_id` property has been removed. Use `self.index` to find this script in `self.match_config.script_configurations`; the id is `self.match_config.script_configurations[self.index].script_id`.
- 🛠 `Bot`/`Hivemind`/`Script`
  - ✨ Added `self.renderer.can_render` - `True` if this agent can render, `False` if rendering has been disabled
  - ✨ Added `update_rendering_status`, which lets you request for rendering to be enabled. Does nothing if rendering is set to `DebugRendering.AlwaysOff`. If the status of this agent is successfully updated, `self.renderer.can_render` will change.
    ```python
    def update_rendering_status(
        self,
        status: bool,
        index: int | None = None,
        is_bot: bool = True,
    ):
    ```
    `Script.update_rendering_status` defaults `is_bot` to `False`. `Bot` and `Hivemind` default it to `True`.
- 🛠 `load_player_config` is now only for loading `CustomBot` type players
- ✨ `load_psyonix_config` has been added for loading `PsyonixBot` type players
- 🛠 Reworked `PlayerConfiguration` -
  Most values are now contained in `variety: PlayerClass`.
  [See the definition of `PlayerConfiguration`](https://github.com/RLBot/flatbuffers-schema/blob/488b414e2a046c15cd394c1fd4788fdc9074cefe/schema/matchconfig.fbs#L62-L76)

## RLBot v4 to v5

### 🛠 `.cfg` -> `.toml`

Instead of using `.cfg` files with a format that's only parsed properly by Python,
RLBot v5 now uses the standard `.toml` format. This changes makes it easy to grab
your language's off-the-shelf TOML parser to read the configuration file and
get the same data that RLBot would.

To see how TOML works, check out the [TOML spec](https://toml.io/en/).

#### Automated conversion from v4 `cfg` to v5 `toml`

Alternatively, to automate the conversion between the two formats, you can use this Python script: [RLBot/python-interface/tests/cfg_to_toml.py](https://github.com/RLBot/python-interface/blob/master/tests/cfg_to_toml.py)

This script converts bot and loadout `.cfg` files only. It does not convert match config files.

This script can then be used like this: `python cfg_to_toml.py necto.cfg necto.bot.toml`

#### Bot & script config files

There's a new naming convention for the toml files:

- Config files that define bots MUST either be named `bot.toml` or end in `.bot.toml`. Here are examples of valid names:
  - `bot.toml`
  - `Necto.bot.toml`
  - `atba.bot.toml`
- Config files that define scripts MUST either be named `script.toml` or end in `.script.toml`. Here are examples of valid names:
  - `script.toml`
  - `tron.script.toml`
  - `SCB.script.toml`

It should also be noted that whatever prefixes the `.bot.toml`/`.script.toml` file name will not be used by anything in RLBot.

Example of a `bot.toml` file that runs in a virtual environment:

```toml
[settings]
agent_id = "rolv-soren/necto"
name = "Necto"
loadout_file = "loadout.toml"
run_command = ".\\venv\\Scripts\\python bot.py"
run_command_linux = "./venv/bin/python bot.py"
logo_file = "necto_logo.png"

[details]
description = "Necto is the official RLGym community bot, trained using PPO with workers run by people all around the world."
fun_fact = "Necto uses an attention mechanism, commonly used for text understanding, to support any number of players"
source_link = "https://github.com/Rolv-Arild/Necto"
developer = "Rolv, Soren, and several contributors"
language = "rlgym"
tags = ["1v1", "teamplay"]
```

Example of a `script.toml` file that runs in the global Python environment:

```toml
[settings]
agent_id = "rlbot-community/script-example"
name = "Script Example"
run_command = "python render.py"
run_command_linux = "python3 render.py"
logo_file = "logo.png"

[details]
description = "Script example"
fun_fact = "This is just an example TOML!"
source_link = ""
developer = "The RLBot community"
language = "python"
tags = []
```

- `[settings]` - Used by both RLBot & the GUI
  - `agent_id` - The static, unique id that is associated with this bot.
    - Preferred format is `"author/bot-name"`
  - `name` - The name of the bot/script.
  - `loadout_file` - The path to the loadout file for the bot.
  - `run_command` - The command to run the bot/script on Windows.
  - `run_command_linux` - The command to run the bot/script on Linux. If it is empty on Linux, RLBot runs `run_command` through Wine.
  - `root_dir` - The working directory for the run command, relative to the config file.
  - `hivemind` - Set to `true` for a hivemind bot.
  - `environment` - A table of environment variables. You can add platform-specific tables with `[settings.environment.windows]` and `[settings.environment.linux]`.
  - `logo_file` - The path to the logo file for the bot/script.
- `[details]` - Used only by the GUI
  - `description` - A description of the bot/script.
  - `fun_fact` - A fun fact about the bot/script.
  - `source_link` - A link to the source code of the bot/script.
  - `developer` - The developer(s) of the bot/script.
  - `language` - The language the bot/script is written in.
  - `tags` - A list of tags that describe the bot/script. Possible tags:
    - `1v1`
    - `2v2`
    - `3v3`
    - `teamplay`
    - `goalie` - Only add this tag if your bot only plays as a goalie; this directly contrasts with the teamplay tag!
    - `hoops`
    - `dropshot`
    - `snow-day`
    - `rumble`
    - `spike-rush`
    - `heatseeker`
    - `memebot`

#### Match config files

A match config file describes the match, mutators, cars, and scripts:

```toml
[rlbot]
launcher = "Steam"
auto_start_agents = true
wait_for_agents = true
performance_monitor = "ShowWhenSuboptimal"

[match]
game_mode = "Soccar"
game_map_upk = "Stadium_P"
skip_replays = false
start_without_countdown = false
existing_match_behavior = "Restart"
enable_rendering = "OffByDefault"
enable_state_setting = true
auto_save_replay = false
freeplay = false

[mutators]
match_length = "FiveMinutes"

[[cars]]
config_file = "necto/bot.toml"
team = 0
type = "RLBot"

[[cars]]
team = 1
type = "Psyonix"
skill = "AllStar"

[[cars]]
team = 0
type = "Human"

[[scripts]]
config_file = "render_test/script.toml"
auto_start = true
```

- `[rlbot]`
  - `launcher` - `Steam`, `Epic`, `Custom`, or `NoLaunch`.
  - `launcher_arg` - Used with `Launcher.Custom`. Use `"legendary"` or `"heroic"`.
  - `auto_start_agents` - Start bots and scripts that have a `run_command`.
  - `wait_for_agents` - Start the match only after all bots and scripts have connected and finished initialization.
  - `performance_monitor` - `ShowWhenSuboptimal`, `AlwaysShow`, or `NeverShow`.
- `[match]`
  - `game_mode` - `Soccar`, `Hoops`, `Dropshot`, `Snowday`, `Rumble`, `Heatseeker`, `Gridiron`, or `Knockout`. The value `"soccer"` is an alias for `Soccar`.
  - `game_map_upk` - The map UPK file name.
  - `skip_replays` - Skip goal replays.
  - `start_without_countdown` - Start without a kickoff countdown.
  - `existing_match_behavior` - `Restart`, `ContinueAndSpawn`, or `RestartIfDifferent`.
  - `enable_rendering` - `OffByDefault`, `OnByDefault`, or `AlwaysOff`. A boolean is also accepted: `true` maps to `OnByDefault`, and `false` maps to `AlwaysOff`.
  - `enable_state_setting` - Allow bots and scripts to change the game state.
  - `auto_save_replay` - Save the match replay.
  - `freeplay` - Start in Freeplay instead of an exhibition match.
- `[mutators]` - Mutator settings. Use enum names as strings, for example `match_length = "TwentyMinutes"`.
- `[[cars]]`
  - `config_file` - Path to a bot config file. The path is relative to the match config file.
  - `team` - `0`/`1` or `"blue"`/`"orange"`.
  - `type` - `RLBot`, `Psyonix`, or `Human`.
  - `name` - Optional name override.
  - `loadout_file` - Optional loadout override, relative to the match config file. Use `""` to suppress the loadout.
  - `auto_start` - Start the agent automatically. Defaults to `true`.
  - `skill` - Psyonix bot skill: `Beginner`, `Rookie`, `Pro`, or `AllStar`.
- `[[scripts]]`
  - `config_file` - Path to a script config file. The path is relative to the match config file.
  - `auto_start` - Start the script automatically. Defaults to `true`.

TOML enum values must be names represented as strings. Numeric enum indices are not accepted.

#### Loadout config files

Most loadout keys have stayed the same. Only the headers are differently named.

The v4 `primary_color_lookup` and `secondary_color_lookup` keys are not supported by the v5 TOML loadout parser. The conversion script drops them.

- `[Bot Loadout]` -> `[blue_loadout]`
- `[Bot Loadout Orange]` -> `[orange_loadout]`
- `[Bot Paint Blue]` -> `[blue_loadout.paint]`
- `[Bot Paint Orange]` -> `[orange_loadout.paint]`

Example of a `loadout.toml` file:

```toml
[blue_loadout]
# Primary Color selection
team_color_id = 29
# Secondary Color selection
custom_color_id = 0
# Car type (Octane, Merc, etc)
car_id = 23
# Type of decal
decal_id = 6083
# Wheel selection
wheels_id = 1580
# Boost selection
boost_id = 35
# Antenna Selection
antenna_id = 0
# Hat Selection
hat_id = 0
# Paint Type (for first color)
paint_finish_id = 0
# Paint Type (for secondary color)
custom_finish_id = 0
# Engine Audio Selection
engine_audio_id = 6919
# Car trail Selection
trails_id = 3220
# Goal Explosion Selection
goal_explosion_id = 4118

[orange_loadout]
team_color_id = 69
custom_color_id = 0
car_id = 23
decal_id = 6083
wheels_id = 1580
boost_id = 35
antenna_id = 0
hat_id = 0
paint_finish_id = 1681
custom_finish_id = 1681
engine_audio_id = 5635
trails_id = 3220
goal_explosion_id = 4118

[blue_loadout.paint]
car_paint_id = 12
decal_paint_id = 12
wheels_paint_id = 12
boost_paint_id = 12
antenna_paint_id = 0
hat_paint_id = 0
trails_paint_id = 12
goal_explosion_paint_id = 12

[orange_loadout.paint]
car_paint_id = 12
decal_paint_id = 12
wheels_paint_id = 12
boost_paint_id = 12
antenna_paint_id = 0
hat_paint_id = 0
trails_paint_id = 12
goal_explosion_paint_id = 12
```

### 🛠 `main.py`

In RLBot v5, every bot is now more similar to v4's `StandaloneBot`.
This means that your bot **MUST** call its `run` method at the bottom of the file,
or else ***IT WILL NOT RUN***.

`flat.ControllerState` replaces v4 `SimpleControllerState`.

Here is a minimal example of a bot in RLBot v5:

```python
from rlbot.flat import *
from rlbot.managers import Bot


class MyBot(Bot):
    def initialize(self):
        """
        Called for all heaver initialization that needs to happen.
        Field info (`self.field_info`) and match settings (`self.match_config`) are fully loaded at this point, and won't return garbage data.

        `self.index`, `self.team`, and `self.name` are also available.
        """

        # A little known feature of even v4,
        # bots have a `logger` attribute that can be used to log messages.
        self.logger.info("Setting default values that require more match info!")

    def get_output(self, packet: GamePacket) -> ControllerState:
        """
        Where all the logic of your bot gets its input and returns its output.
        """

        return ControllerState()


if __name__ == "__main__":
    # This is the entry point for the bot.
    MyBot().run()

```

### 🛠 `BaseAgent`/`StandaloneBot` -> `Bot`

There have been several changes to how you access data like field info, ball prediction, etc.

- 🛠 `SimpleControllerState` -> `flat.ControllerState`. `get_output` returns `flat.ControllerState`.
- 🛠 `def __init__(self, name: str, team: int, index: int)` -> `def __init__(self, default_agent_id: str | None = None)`
  - These variables are no longer known at this time.
  - `default_agent_id` - Use this hardcoded value if the environment variable `RLBOT_AGENT_ID` is not set. This is useful when manually starting the bot, as only running `python bot.py` is required. If `None`, your bot will still require the environment variable `RLBOT_AGENT_ID`. An example of setting the default agent id:

    ```python
    if __name__ == "__main__":
      # This is the entry point for the bot.
      MyBot("author/bot-name").run()
    ```

  - NOTE: This method is similar-ish to the "early start" of v4, but you probably shouldn't use it. If you want to define default variables, the following is more Pythonic:

    ```python
    class MyBot(Bot):
        my_variable = None
        counter = 1
    ```

    These variables can then be accessed like normal via `self.my_variable` and `self.counter`.

    If you need to perform more complex initialization, it's recommended you use `initialize` instead.
- 🛠 `run(self, *, wants_match_communications: bool=True, wants_ball_predictions: bool=True)`
  - Consider setting these to `False` for machine learning bots that don't use these as input. Python doesn't just skip deserializing these packets, RLBotServer never sends them in the first place.
  - Match comms may arrive with high frequency, and ball prediction packets tend to be on the larger side so this reduces latency and gives your bot more processing time.
  - Example usage:

    ```python
    if __name__ == "__main__":
      # This is the entry point for the bot.
      MyBot().run(wants_match_communications=False, wants_ball_predictions=False)
    ```

- 🛠 `initialize` - This method blocks the match from starting until it's finished running. All heavy initialization should be done here, as the purpose of the match not starting is to ensure that all bots had time to boot up and are ready to go.
- ✨ `retire` - Called when the bot or script shuts down. Override it to release resources.
- 🛠 `self.get_field_info()` -> `self.field_info` - Example:

  ```python
  from rlbot.flat import *
  from rlbot.managers import Bot


  class MyBot(Bot):
      def initialize(self):
          # Log a yellow warning if the number of boost pads is not 34 pads in a standard map!
          if len(self.field_info.boost_pads) != 34:
              self.logger.warning(
                  "The standard number of boost pads is 34, but this map has %d:%s",
                  len(self.field_info.boost_pads),
                  "\n".join(map(str, self.field_info.boost_pads)),
              )

      def get_output(self, packet: GamePacket) -> ControllerState:
          return ControllerState()


  if __name__ == "__main__":
      MyBot().run()

  ```

- 🛠 `self.get_match_settings()` -> `self.match_config` - Example:

  ```python
  from rlbot.flat import *
  from rlbot.managers import Bot


  class MyBot(Bot):
      gravity = -650

      def initialize(self):
          match self.match_config.mutators.gravity:
              case GravityMutator.Low:
                  self.gravity /= 2
              case GravityMutator.High:
                  self.gravity *= 1.75
              case GravityMutator.SuperHigh:
                  self.gravity *= 5
              case GravityMutator.Reverse:
                  self.gravity *= -1

      def get_output(self, packet: GamePacket) -> ControllerState:
          return ControllerState()


  if __name__ == "__main__":
      MyBot().run()

  ```

- 🛠 `self.get_ball_prediction_struct()` -> `self.ball_prediction`
- ⛔ `def is_hot_reload_enabled(self) -> bool` - This method is no longer needed, and as such as been removed.
- ⛔ `get_rigid_body_tick`, `load_config`, `get_extra_pids`, and `get_helper_process_request` have been removed.
- 🛠 `def set_game_state(self, game_state: GameState)` has been replaced by two methods. The v4 helper wrappers (`GameState`, `BallState`, `CarState`, `Physics`, `GameInfoState`) are replaced by flatbuffer classes:

  ```python
  def set_game_state(self, game_state: flat.DesiredGameState): ...

  def set_game_state_parts(
      self,
      balls: dict[int, flat.DesiredBallState] | None = None,
      cars: dict[int, flat.DesiredCarState] | None = None,
      match_info: flat.DesiredMatchInfo | None = None,
  ): ...
  ```

  For `balls` and `cars`, the `int` key is the index of the ball or car you want to modify.

  The `commands` parameter has been removed. Use `send_console_command` instead:

  ```python
  def send_console_command(self, cmd: str | flat.ConsoleCommand): ...
  ```

  `DesiredGameState` contains only `ball_states`, `car_states`, and `match_info`. Boost states, `paused`, and `end_match` are no longer available through state setting.

  Example usage, where the game speed is set to 2x:

  ```python
  from rlbot.flat import DesiredMatchInfo

  # ...

  self.set_game_state_parts(
      match_info=DesiredMatchInfo(game_speed=2)
  )
  ```

  The same example with a full `DesiredGameState`:

  ```python
  from rlbot.flat import DesiredGameState, DesiredMatchInfo

  # ...

  self.set_game_state(
      DesiredGameState(match_info=DesiredMatchInfo(game_speed=2))
  )
  ```

- ✨ `set_loadout` lets you set a bot loadout. `Bot.set_loadout` takes an optional `index`; `Script.set_loadout` and `Hivemind.set_loadout` require `index`.

- 🛠 QuickChats & MatchComms have been combined into one
  - `def handle_quick_chat(self, index: int, team: int, quick_chat: QuickChats)` - This method has been replaced by the following, where `content` is a `bytes` object that contains the message, and `display` is an optional `str` that was owned in-game as a v4 QuickChat used to:

    ```python
    from rlbot.flat import *

    # ...

    def handle_match_comm(
        self,
        index: int,
        team: int,
        content: bytes,
        display: str | None,
        team_only: bool,
    ):
        # Be careful with `content`, it can be anything! Make sure to validate it before using it.

        self.logger.info(f"Received match communication from index {index}! {display}")
    ```

  - `def send_quick_chat(self, team_only: bool, quick_chat: QuickChats)` -> `def send_match_comm(self, content: bytes, display: str | None = None, team_only: bool = False)` - Example:

    ```python
    from rlbot.flat import *

    # ...

    # Print "What a save!" in the chat for all players to see
    # Note: `b""` is an empty byte string, which is the equivalent of `None` for bytes.
    # We're using it here to show that we don't need to send any extra data with the message.
    self.send_match_comm(b"", "What a save!")

    # Send "15 bot_has_ball" to only our team, with no message to print to the screen
    # Unlike v4 which operated on an honor system, v5 will not send this message to the other team
    self.send_match_comm(b"15 bot_has_ball", team_only=True)
    ```

  - `Hivemind.send_match_comm` takes `index` as its first argument:

    ```python
    def send_match_comm(
        self,
        index: int,
        content: bytes,
        display: str | None = None,
        team_only: bool = False,
    ): ...
    ```

  - The v4 `self.matchcomms` and `matchcomms_root` interface has been removed.

### ✨ New managers

- `rlbot.managers.Script` replaces v4 `BaseScript`.
- `rlbot.managers.Hivemind` controls multiple cars in one process. `get_outputs` returns a dict from car index to `flat.ControllerState`.
- `rlbot.managers.MatchManager` starts, stops, and controls matches programmatically.

### 🛠 Rendering

- ✨ `draw_polyline_3d` should now be preferred as it allows more lines to be drawn per tick.
- ✨ `TextHAlign` is for horizontal text alignment, and can be `Left`, `Center`, or `Right`
- ✨ `TextVAlign` is for vertical text alignment, and can be `Top`, `Center`, or `Bottom`
- ✨ `BallAnchor`/`CarAnchor` specifies a point offset from a ball or car on the field. In order words, a point that is relative to a ball's/car's position and orientation.
  Note: Unless you want to track a different object, this will continuously update the position until the entity is removed. This means that you only have to re-render the line when, for example, a car is demo'd or when the ball is scored and the next kickoff starts.
- ✨ `RenderAnchor` specifies either a `BallAnchor` or `CarAnchor` alongside `Vector3` that's relative to the center of the field.
  Note: Useful if you want, for example, a string that follows a car around the field but is always `z=-100` under the car without the car's orientation being considered.
- 🛠 `begin_rendering` is now REQUIRED to be called before any rendering is done, and `end_rendering` must be called to send the registered renders to RLBot. You can specify a `group_id` when calling `begin_rendering`. A group of renders will persist in the game until another render group is sent with the same `group_id`.
- 🛠 `clear_screen` has been renamed to `clear_render_group`
- 🛠 `clear_all_touched_render_groups` has been renamed to `clear_all_render_groups`
- 🛠 All built-in colors defined within `Renderer` are now variables instead of functions. `Renderer.transparent` is also available.
- 🛠 `Renderer.create_color` argument order changed from v4 `(alpha, red, green, blue)` to `(red, green, blue, alpha=255)`.
- ✨ `set_default_color(color)` sets the color used when a draw call does not provide a color. The default is white.
- ✨ `set_resolution(screen_width, screen_height)` switches 2D coordinates from screen-space `0..1` to pixel coordinates.
- ✨ `context(group_id, default_color)` is a context manager that calls `begin_rendering` and `end_rendering` for you.
- ✨ `draw(render)` adds a flatbuffer render message to the current render group.
- ✨ `can_render` is `True` when this agent can render. `update_rendering_status` requests a render status change.
- ⛔ `draw_line_2d`, `draw_polyline_2d`, and `draw_line_2d_3d` are removed.
- 🛠 `draw_line_3d` is now defined as follows:

  ```python
  def draw_line_3d(
      self,
      start: flat.RenderAnchor | flat.BallAnchor | flat.CarAnchor | flat.Vector3,
      end: flat.RenderAnchor | flat.BallAnchor | flat.CarAnchor | flat.Vector3,
      color: flat.Color | None = None,
  ): ...
  ```

- 🛠 `draw_string_3d` is now defined as follows:

  ```python
  def draw_string_3d(
      self,
      text: str,
      anchor: flat.RenderAnchor | flat.BallAnchor | flat.CarAnchor | flat.Vector3,
      scale: float,
      foreground: flat.Color | None = None,
      background: flat.Color | None = None,
      h_align: flat.TextHAlign = flat.TextHAlign.Left,
      v_align: flat.TextVAlign = flat.TextVAlign.Top,
  ): ...
  ```

  Note: `foreground` is the text color. A `None` background is transparent.
- 🛠 `draw_string_2d` is now defined as follows:

  ```python
  def draw_string_2d(
      self,
      text: str,
      x: float,
      y: float,
      scale: float,
      foreground: flat.Color | None = None,
      background: flat.Color | None = None,
      h_align: flat.TextHAlign = flat.TextHAlign.Left,
      v_align: flat.TextVAlign = flat.TextVAlign.Top,
  ): ...
  ```

  Note: `x` and `y` use screen-space coordinates from 0 to 1 by default. Use `set_resolution` to use pixel coordinates. `foreground` is the text color. A `None` background is transparent.
- 🛠 `draw_rect_2d` is now defined as follows:

  ```python
  def draw_rect_2d(
      self,
      x: float,
      y: float,
      width: float,
      height: float,
      color: flat.Color | None = None,
      h_align: flat.TextHAlign = flat.TextHAlign.Left,
      v_align: flat.TextVAlign = flat.TextVAlign.Top,
  ): ...
  ```

  The `filled` and `centered` parameters from v4 are removed. Use `h_align` and `v_align` to align the rectangle.
- 🛠 `draw_rect_3d` is now defined as follows:

  ```python
  def draw_rect_3d(
      self,
      anchor: flat.RenderAnchor | flat.BallAnchor | flat.CarAnchor | flat.Vector3,
      width: float,
      height: float,
      color: flat.Color | None = None,
      h_align: flat.TextHAlign = flat.TextHAlign.Left,
      v_align: flat.TextVAlign = flat.TextVAlign.Top,
  ): ...
  ```

  The `filled` and `centered` parameters from v4 are removed. Use `h_align` and `v_align` to align the rectangle.

### 🛠 `BallPrediction`

- 🛠 Now 120 Hz instead of 60 Hz. The prediction covers 6 seconds and has 720 slices.
- ⛔ `num_slices` has been removed due to it not being needed anymore.
  - The length of the list `slices` is now limited to the number of slices in the prediction. Iterating over the list until the end is now the proper way to access all the data.

### 🛠 `FieldInfoPacket` -> `FieldInfo`

- ⛔ `num_boosts` and `num_goals` have been removed due to them not being needed anymore.
  - The length of the lists `boost_pads` and `goals` are now limited to the number of boosts and goals on the field. Iterating over the lists until the end is now the proper way to access all the data.
- ✨ `tiles` - Static dropshot tile information. Each `Tile` has `location` and `team`.

### 🛠 `MatchSettings` -> `MatchConfiguration`

- ✨ `auto_start_agents` - Whether or not RLBot should automatically start the bots & scripts. If set to `False`, they will not start until the user manually starts them.
- ✨ `wait_for_agents` - If `True`, RLBot starts the match only after all bots and scripts have connected and finished initialization. If `False`, the match starts as soon as the map loads.
- ✨ `player_configurations` - The list of players in the match. Replaces v4 `player_configuration` and `num_players`.
- ✨ `script_configurations` - The scripts that are running in the match.
- ✨ `freeplay` - Whether or not to start the match in Freeplay instead of a normal Exhibition match. May be useful for testing purposes.
- ✨ `performance_monitor` - Controls the in-game performance monitor: `PerformanceMonitor.ShowWhenSuboptimal`, `AlwaysShow`, or `NeverShow`.
- 🛠 `enable_rendering` - Changed from `bool` to `DebugRendering` (`OffByDefault`, `OnByDefault`, `AlwaysOff`). TOML still accepts a boolean for compatibility. The default is `OffByDefault`.
- ⛔ `enable_lockstep` - Removed.
- 🛠 `instant_start` - The Python field keeps this name. The TOML key is `start_without_countdown`.
- 🛠 `game_mode` - `GameMode.Soccer` is now `Soccar`, and `GameMode.Hockey` is now `Snowday`. `GameMode.Knockout` is new. TOML also accepts `"soccer"` as an alias for `Soccar`.
- ✨ `launcher` & `launcher_arg` - How RLBot should start the game. The options are:
  - `Launcher.Steam` - Start the game through Steam.
    - `launcher_arg` does nothing
  - `Launcher.Epic` - Windows only - Start the game through the Epic Games Store.
    - No `launcher_arg` required anymore!
  - `Launcher.Custom` - Start the game through a custom method. Currently:
    - `launcher_arg = "legendary"` - Start the game through the Epic Games Store via the Legendary launcher.
    - `launcher_arg = "heroic"` - Start the game through the Heroic Launcher.
  - `Launcher.NoLaunch` - The game will not be started by RLBot.
- ⛔ `game_map` - Use `game_map_upk` instead. If you don't know the file names:

  ```python
  import random

  from rlbot.utils.maps import GAME_MAP_TO_UPK, STANDARD_MAPS

  # grab random map name from the list STANDARD_MAPS
  random_map = random.choice(STANDARD_MAPS)

  # convert the map name to the upk file name
  game_map_upk = GAME_MAP_TO_UPK[random_map]
  ```

  See [tests/run_forever.py](https://github.com/RLBot/python-interface/blob/master/tests/run_forever.py) for a more complete example on running a match with a random map.

- 🛠 `mutator_settings` -> `mutators` + new options!

    Interested in what mutators go with what games modes? Check out [this list](https://github.com/RLBot/python-interface/tree/master/tests/gamemodes)!

  - ✨ `multi_ball`
    - `MultiBallMutator.One`
    - `MultiBallMutator.Two`
    - `MultiBallMutator.Four`
    - `MultiBallMutator.Six`
  - ✨ `max_time`
    - `MaxTimeMutator.Unlimited`
    - `MaxTimeMutator.OneMinute` through `MaxTimeMutator.FifteenMinutes`
  - ✨ `game_event`
    - `GameEventMutator.Default`
    - `GameEventMutator.Haunted`
    - `GameEventMutator.Rugby`
  - ✨ `audio`
    - `AudioMutator.Default`
    - `AudioMutator.Haunted`
  - 🛠 `max_score`
    - ✨ `MaxScoreMutator.SevenGoals`
    - ✨ `MaxScoreMutator.TenGoals`
    - ✨ `MaxScoreMutator.TwentyGoals`
    - ✨ `MaxScoreMutator.ThirtyGoals`
    - ✨ `MaxScoreMutator.FortyGoals`
    - ✨ `MaxScoreMutator.FiftyGoals`
    - ✨ `MaxScoreMutator.SixtyGoals`
    - ✨ `MaxScoreMutator.SeventyGoals`
    - ✨ `MaxScoreMutator.EightyGoals`
    - ✨ `MaxScoreMutator.NinetyGoals`
    - ✨ `MaxScoreMutator.HundredGoals`
    - ✨ `MaxScoreMutator.OneHundredFiftyOneGoals`
  - 🛠 `ball_type`
    - ✨ `BallTypeMutator.Beachball`
    - ✨ `BallTypeMutator.Anniversary`
    - ✨ `BallTypeMutator.Haunted`
    - ✨ `BallTypeMutator.Ekin`
    - ✨ `BallTypeMutator.SpookyCube`
    - ✨ `BallTypeMutator.Egg`
    - ✨ `BallTypeMutator.PlayerSeeking`
    - ✨ `BallTypeMutator.Dropshot`
    - ✨ `BallTypeMutator.ScoreAbsorb`
    - ✨ `BallTypeMutator.Shoe`
    - ✨ `BallTypeMutator.PizzaPuck`
    - ✨ `BallTypeMutator.Strike`
    - ✨ `BallTypeMutator.SpookyBalloon`
  - 🛠 `ball_weight`
    - ✨ `BallWeightMutator.CurveBall`
    - ✨ `BallWeightMutator.BeachBallCurve`
    - ✨ `BallWeightMutator.MagnusFutBall`
    - ✨ `BallWeightMutator.MagnusFutballLess`
    - ✨ `BallWeightMutator.Balloon`
  - 🛠 `ball_size`
    - ✨ `BallSizeMutator.Medium`
  - 🛠 `ball_bounciness`
    - ✨ `BallBouncinessMutator.Lowish`
  - 🛠 `rumble`
    - ✨ `RumbleMutator.DefaultRumble`
    - ✨ `RumbleMutator.HauntedBallBeam`
    - ✨ `RumbleMutator.Tactical`
    - ✨ `RumbleMutator.BatmanRumble`
    - ✨ `RumbleMutator.GrapplingOnly`
    - ✨ `RumbleMutator.HaymakerOnly`
    - ✨ `RumbleMutator.SpikeRushForce`
    - ✨ `RumbleMutator.Rps`
  - 🛠 `boost_strength`
    - ✨ `BoostStrengthMutator.Five`
  - 🛠 `gravity`
    - ✨ `GravityMutator.Reverse`
  - 🛠 `demolish`
    - ✨ `DemolishMutator.OnContactFf`
    - ✨ `DemolishMutator.OnBallContact`
    - ✨ `DemolishMutator.OnBallContactFf`
    - ✨ `DemolishMutator.OnBallContactSilent`
    - ✨ `DemolishMutator.OnBallContactFfSilent`
  - ✨ `ball_gravity`
    - ✨ `BallGravityMutator.Default`
    - ✨ `BallGravityMutator.Low`
    - ✨ `BallGravityMutator.High`
    - ✨ `BallGravityMutator.SuperHigh`
  - ✨ `territory`
    - ✨ `TerritoryMutator.Off`
    - ✨ `TerritoryMutator.Territory`
  - ✨ `stale_ball`
    - ✨ `StaleBallMutator.Unlimited`
    - ✨ `StaleBallMutator.ThirtySeconds`
  - ✨ `jump`
    - ✨ `JumpMutator.Default`
    - ✨ `JumpMutator.Grounded`
    - ✨ `JumpMutator.Two`
    - ✨ `JumpMutator.Three`
    - ✨ `JumpMutator.Four`
    - ✨ `JumpMutator.Unlimited`
    - ✨ `JumpMutator.NoJumps`
  - ✨ `dodge_timer`
    - ✨ `DodgeTimerMutator.OnePointTwentyFiveSeconds`
    - ✨ `DodgeTimerMutator.TwoSeconds`
    - ✨ `DodgeTimerMutator.ThreeSeconds`
    - ✨ `DodgeTimerMutator.Unlimited`
  - ✨ `input_restriction`
    - ✨ `InputRestrictionMutator.Default`
    - ✨ `InputRestrictionMutator.Backwards`
  - ✨ `possession_score` - `PossessionScoreMutator.Off`, `OneSecond`, `TwoSeconds`, or `ThreeSeconds`.
  - ✨ `demolish_score` - `DemolishScoreMutator.Zero`, `One`, `Two`, or `Three`.
  - ✨ `normal_goal_score` - `NormalGoalScoreMutator.One`, `Zero`, `Two`, `Three`, `Five`, or `Ten`.
  - ✨ `aerial_goal_score` - `AerialGoalScoreMutator.One`, `Zero`, `Two`, `Three`, `Five`, or `Ten`.
  - ✨ `assist_goal_score` - `AssistGoalScoreMutator.Zero`, `One`, `Two`, or `Three`.
  - ✨ `scoring_rule` - `ScoringRuleMutator.Default` or `ScoringRuleMutator.Disabled`.
  - ✨ `tri_tip_mode` - `TriTipModeMutator.Off` or `Tritip`.
  - ✨ `locked_damage_phase` - `LockedDamagePhaseMutator.Default` or `High`.
  - ✨ `spawn_demoball` - `SpawnDemoballMutator.Off` or `On`.
  - ✨ `boost_restriction` - `BoostRestritionMutator.Default` or `AerialOnly`. The enum class name has this spelling in the schema.
  - ✨ `keep_up_rules` - `KeepUpRulesMutator.Off`, `EnabledIncrement`, or `Enabled`.
  - ✨ `match_admin` - `MatchAdminMutator.Off` or `On`.

### 🛠 `GameTickPacket` -> `GamePacket`

- 🛠 `game_cars` -> `players`
  - 🛠 `PlayerInfo`
    - 🛠 `jumped` -> `has_jumped`
    - 🛠 `double_jumped` -> `has_double_jumped`
    - 🛠 `is_super_sonic` -> `is_supersonic`
    - 🛠 `spawn_id` -> `player_id`
    - 🛠 `boost` is now a `float` from 0 to 100.
    - ✨ `latest_touch` - The last time the player touched the ball.
      - Will be `None` if the player has not touched the ball.
      - Uses `Touch` fields `game_seconds`, `location`, `normal`, and `ball_index`.
      - The v4 `player_name`, `time_seconds`, `hit_location`, `hit_normal`, `team`, and `player_index` fields are gone.
    - ✨ `air_state` - The current state of the car in the air. Possible values are:
      - `AirState.OnGround` - All 4 wheels are touching the ground.
      - `AirState.Jumping` - Lasts while `jump` is being held by the player
      - `AirState.DoubleJumping` - Lasts for ~13 ticks.
      - `AirState.Dodging` - Lasts for the duration of the torque applied by the dodge, or ~79 ticks.
      - `AirState.InAir` - The car is in the air, but not in any of the other states.
    - ✨ `dodge_timeout` - How long until the player cannot dodge or double jump anymore. `-1` while on the ground or after the dodge window expires. A dodge is possible for 1.25 seconds after the first jump, plus up to 0.2 seconds depending on how long jump was held.
    - ✨ `has_dodged` - A complement to `has_double_jumped`. `True` when the player has dodged since it left the ground.
    - ✨ `dodge_elapsed` - The time, in seconds, since the last dodge started. Resets to 0 when the player lands.
    - ✨ `dodge_dir` - A `Vector2` unit direction of the latest dodge. It is `(0, 0)` for a stall.
    - ✨ `last_input` - The last controller input the player used.
    - ✨ `rumble_item`, `time_until_next_item`, and `max_time_until_next_item` - The current Rumble item and item timer information.
    - ✨ `accolades` - A list of the accolades (as strings) the player earned in the latest tick. The list clears every tick. Here are some examples of different accolades:
      - `Win`, `Loss`, `TimePlayed`
      - `Shot`, `Assist`, `Center`, `Clear`, `PoolShot`
      - `Goal`, `AerialGoal`, `BicycleGoal`, `BulletGoal`, `BackwardsGoal`, `LongGoal`, `OvertimeGoal`, `TurtleGoal`
      - `AerialHit`, `BicycleHit`, `BulletHit`, `JuggleHit`, `FirstTouch`, `BallHit`
      - `Save`, `EpicSave`, `FreezeSave`
      - `HatTrick`, `Savior`, `Playmaker`, `MVP`
      - `FastestGoal`, `SlowestGoal`, `FurthestGoal`, `OwnGoal`
      - `MostBallTouches`, `FewestBallTouches`, `MostBoostPickups`, `FewestBoostPickups`, `BoostPickups`
      - `CarTouches`, `Demolition`, `Demolish`
      - `LowFive`, `HighFive`
    - 🛠 `is_demolished` -> `demolished_timeout` - `-1` if the player is not demolished, otherwise the time remaining until the player respawns.
    - ⛔ `has_wheel_contact` - this is directly replaced by `air_state == AirState.OnGround`
- 🛠 `game_boosts` -> `boost_pads`
- 🛠 `game_teams` -> `teams`
- ⛔ `num_cars`, `num_boost` (v4 spelling), and `num_teams` have been removed due to them not being needed anymore.
  - The length of the lists `players`, `boost_pads`, and `teams` are now limited to the number of cars and boosts in the match. Iterating over the lists until the end is now the proper way to access all the data.
- 🛠 `game_ball` -> `balls` - `balls` is now a list, and RLBot officially supports multiple balls in a single match. However, there are also times in a normal game where this list has 0 items - it's recommended that this is checked for near the start of your logic, so your bot doesn't accidentally throw hundreds of errors.

  ```python
  def get_output(self, packet: GamePacket) -> ControllerState:
      if len(packet.balls) == 0:
          return ControllerState()

      # Your logic here
      # ...

  ```

- ✨ `tiles` - The dropshot tile damage levels as `TileDamageLevel` values. The v4 `dropshot_tiles` and `num_tiles` fields are removed.
- 🛠 `BallInfo`
  - ⛔ `latest_touch` has been removed due to it now being tracked in `PlayerInfo`
  - ⛔ `drop_shot_info` has been removed due to RLBot not getting any dropshot data.
  - ✨ `charge_level` - Dropshot ball charge level: `-1` for not dropshot, `0` for no charge, `1` for charged, or `2` for supercharged.
  - ✨ `target_speed` - Heatseeker homing target speed. `0` when the ball is not a heatseeker ball.
  - 🛠 `collision_shape` -> `shape`
    - Old `collision_shape` type:

      ```python
      class CollisionShape:
          type: ShapeType
          box: BoxShape
          sphere: SphereShape
          cylinder: CylinderShape
      ```

    - The new `shape` is just a union of the possible types:

      ```python
      shape: BoxShape | SphereShape | CylinderShape
      ```

- 🛠 `game_info` -> `match_info`
  - ✨ `last_spectated` - The index of the player who was most recently spectated by the host.
  - ⛔ `is_round_active`, `is_kickoff_pause`, and `is_match_ended`
    - `is_round_active` is directly replaced by `match_phase == MatchPhase.Active`
    - `is_kickoff_pause` is directly replaced by `match_phase == MatchPhase.Kickoff`
    - `is_match_ended` is directly replaced by `match_phase == MatchPhase.Ended`
  - ✨ `match_phase` - The current state of the game. The options are:
    - `MatchPhase.Inactive` - The game is not running.
    - `MatchPhase.Countdown` - The 3.. 2.. 1.. countdown before a kickoff.
    - `MatchPhase.Kickoff` - After the countdown, but before the ball has been hit. The match automatically proceeds to `Active` after 2 seconds.
    - `MatchPhase.Active` - Normal game play.
    - `MatchPhase.GoalScored` - A goal has been scored and the goal animation is playing.
    - `MatchPhase.Replay` - The goal replay is playing.
    - `MatchPhase.Paused` - The game is paused.
    - `MatchPhase.Ended` - The match finished and is on the end screen.
