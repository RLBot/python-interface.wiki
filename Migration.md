## RLBot v4 to v5

Legend: ✨=new, 🛠=reworked/changed, ⛔=removed

### 🛠 `.cfg` -> `.toml`

Instead of using `.cfg` files with a format that's only parsed properly by Python,
RLBot v5 now uses the standard `.toml` format. This changes makes it easy to grab
your language's off-the-shelf TOML parser to read the configuration file and
get the same data that RLBot would.

To see how TOML works, check out the [TOML spec](https://toml.io/en/).

todo: example of migrating `bot.cfg` to `bot.toml` and `appearance.cfg` to `loadout.toml`

### 🛠 `main.py`

In RLBot v5, every bot is now more similar to v4's `StandaloneBot`.
This means that your bot **MUST** run it's `run` method at the bottom of the file,
or else ***IT WILL NOT RUN***.

Here is a minimal example of a bot in RLBot v5:

```python
from rlbot.flat import *
from rlbot.managers import Bot


class MyBot(Bot):
    def initialize_agent(self):
        """
        Called for all heaver initialization that needs to happen.
        Field info and match settings are fully loaded at this point, and won't return garbage data.

        NOTE: `self.index` is not set at this point, and should not be used. `self.team` and `self.name` _are_ set with correct information.
        """

        # A little known feature of even v4,
        # bots have a `logger` attribute that can be used to log messages.
        self.logger.info("Setting default values that require more match info!")

    def get_output(self, packet: GameTickPacket) -> ControllerState:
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

- 🛠 `def __init__(self, name: str, team: int, index: int)` -> `def __init__(self)`
  - These variables are no longer known at this time.
  - NOTE: This method is similar-ish to the "early start" of v4, but you probably shouldn't use it. If you want to define default variables, the following is more Pythonic:

    ```python
    class MyBot(Bot):
        my_variable = None
        counter = 1
    ```

    These variables can then be accessed like normal via `self.my_variable` and `self.counter`.

    If you need to perform more complex initialization, it's recommended you use `initialize_agent` instead.
- 🛠 `initialize_agent` - This method blocks the match from starting until it's finished running. All heavy initialization should be done here, as the purpose of the match not starting is to ensure that all bots had time to boot up and are ready to go.
- 🛠 `self.get_field_info()` -> `self.field_info` - Example:

    ```python
    from rlbot.flat import *
    from rlbot.managers import Bot


    class MyBot(Bot):
        def initialize_agent(self):
            # Log a yellow warning if the number of boost pads is not 34 pads in a standard map!
            if len(self.field_info.boost_pads) != 34:
                self.logger.warning(
                    "The standard number of boost pads is 34, but this map has %d:%s",
                    len(self.field_info.boost_pads),
                    "\n".join(map(str, self.field_info.boost_pads)),
                )

        def get_output(self, packet: GameTickPacket) -> ControllerState:
            return ControllerState()


    if __name__ == "__main__":
        MyBot().run()

    ```

- 🛠 `self.get_match_settings()` -> `self.match_settings` - Example:

    ```python
    from rlbot.flat import *
    from rlbot.managers import Bot


    class MyBot(Bot):
        gravity = -650

        def initialize_agent(self):
            match self.match_settings.mutator_settings.gravity_option:
                case GravityOption.Low:
                    self.gravity /= 2
                case GravityOption.High:
                    self.gravity *= 1.75
                case GravityOption.Super_High:
                    self.gravity *= 5
                case GravityOption.Reverse:
                    self.gravity *= -1

        def get_output(self, packet: GameTickPacket) -> ControllerState:
            return ControllerState()


    if __name__ == "__main__":
        MyBot().run()

    ```

- 🛠 `self.get_ball_prediction_struct()` -> `self.ball_prediction`
- ⛔ `def is_hot_reload_enabled(self) -> bool` - This method is no longer needed, and as such as been removed.
- 🛠 `def set_game_state(self, game_state: GameState)` - This method has been replaced by the following, where the `GameState` wrapper has been removed:

    ```python
    def set_game_state(
        self,
        balls: dict[int, DesiredBallState] = {},
        cars: dict[int, DesiredCarState] = {},
        game_info: Optional[DesiredGameInfoState] = None,
        commands: list[ConsoleCommand] = [],
    )
    ```

    For `balls` and `cars`, the `int` key is the index of the ball or car you want to modify.

    Example usage, where the game speed is set to 2x:

    ```python
    from rlbot.flat import DesiredGameInfoState

    # ...

    self.set_game_state(
        game_info=DesiredGameInfoState(game_speed=2)
    )
    ```

- 🛠 QuickChats & MatchComms have been combined into one
  - `def handle_quick_chat(self, index: int, team: int, quick_chat: QuickChats)` - This method has been replaced by the following, where `content` is a `bytes` object that contains the message, and `display` is an optional `str` that was owned in-game as a v4 QuickChat used to:

    ```python
    from rlbot.flat import *

    # ...

    def handle_match_communication(
        self,
        index: int,
        team: int,
        content: bytes,
        display: Optional[str],
        team_only: bool,
    ):
        # Be careful with `content`, it can be anything! Make sure to validate it before using it.

        self.logger.info(f"Received match communication from index {index}! {display}")
    ```

  - `def send_quick_chat(self, team_only: bool, quick_chat: QuickChats)` -> `def send_match_comm(self, content: bytes, display: Optional[str] = None, team_only: bool = False)` - Example:

    ```python
    from rlbot.flat import *

    # ...

    # Print "What a save!" in the chat for all players to see
    # Note: `b""` is an empty byte string, which is the equivalent of `None` for bytes.
    # We're using it here to show that we don't need to send any extra data with the message.
    self.send_match_comm(b"", "What a save!")

    # Send "15 bot_has_ball" to only our team, with no message to print to the screen
    self.send_match_comm(b"15 bot_has_ball", team_only=True)
    ```

### 🛠 `BallPrediction`

- ⛔ `num_slices` has been removed due to it not being needed anymore.
  - The length of the list `slices` is now limited to the number of slices in the prediction. Iterating over the list under the end is now the proper way to access all the data.

### 🛠 `FieldInfoPacket` -> `FieldInfo`

- ⛔ `num_boosts` and `num_goals` have been removed due to them not being needed anymore.
  - The length of the lists `boost_pads` and `goals` are now limited to the number of boosts and goals on the field. Iterating over the lists under the end is now the proper way to access all the data.

### 🛠 `MatchSettings`

- ✨ `auto_start_bots` - Whether or not RLBot should automatically start the bots & scripts. If set to `False`, they will not start until the user manually starts them - HOWEVER, the match will start IMMEDIATELY and will not wait for the bots to connect!
- ✨ `script_configurations` - The scripts that are running in the match.
- ✨ `freeplay` - Whether or not to start the match in Freeplay instead of a normal Exhibition match. May be useful for testing purposes.
- ✨ `launcher` & `game_path` - How RLBot should start the game. The options are:
  - `Launcher.Steam` - Start the game through Steam.
    - `game_path` does nothing
  - `Launcher.Epic` - Windows only - Start the game through the Epic Games Store.
    - No `game_path` required anymore!
  - `Launcher.Custom` - Start the game through a custom method. Currently:
    - `game_path = ""` - The game will not be started by RLBot.
    - `game_path = "legendary"` - Start the game through the Epic Games Store via the Legendary launcher. **Required to use EGS on Linux.**
- ⛔ `game_map` - Use `game_map_upk` instead. If you don't know the file names:

    ```python
    import random

    from rlbot.utils.maps import GAME_MAP_TO_UPK, STANDARD_MAPS

    # grab random map name from the list STANDARD_MAPS
    random_map = random.choice(STANDARD_MAPS)

    # convert the map name to the upk file name
    game_map_upk = GAME_MAP_TO_UPK[random_map]
    ```

- 🛠 `mutator_settings` - New options!

    Interested in what mutators go with what games modes? Check out [this list](https://github.com/VirxEC/python-interface/tree/master/tests/gamemodes)!

  - ✨ `multi_ball`
    - `MultiBall.One`
    - `MultiBall.Two`
    - `MultiBall.Four`
    - `MultiBall.Six`
  - ✨ `max_time_option`
    - `MaxTimeOption.Default`
    - `MaxTimeOption.Eleven_Minutes`
  - ✨ `game_event_option`
    - `GameEventOption.Default`
    - `GameEventOption.Haunted`
    - `GameEventOption.Rugby`
  - ✨ `audio_option`
    - `AudioOption.Default`
    - `AudioOption.Haunted`
  - 🛠 `max_score`
    - ✨ `MaxScore.Seven`
  - 🛠 `ball_type_option`
    - ✨ `BallTypeOption.Beachball`
    - ✨ `BallTypeOption.Anniversary`
    - ✨ `BallTypeOption.Haunted`
    - ✨ `BallTypeOption.Ekin`
    - ✨ `BallTypeOption.SpookyCube`
  - 🛠 `ball_weight_option`
    - ✨ `BallWeightOption.Curve_Ball`
    - ✨ `BallWeightOption.Beach_Ball_Curve`
    - ✨ `BallWeightOption.Magnus_FutBall`
  - 🛠 `ball_size_option`
    - ✨ `BallSizeOption.Medium`
  - 🛠 `ball_size_option`
    - ✨ `BallBouncinessOption.LowishBounciness`
  - 🛠 `rumble_option`
    - ✨ `RumbleOption.Haunted_Ball_Beam`
    - ✨ `RumbleOption.Tactical`
    - ✨ `RumbleOption.BatmanRumble`
  - 🛠 `boost_strength_option`
    - ✨ `BoostStrengthOption.Five`
  - 🛠 `gravity_option`
    - ✨ `GravityOption.Reverse`
