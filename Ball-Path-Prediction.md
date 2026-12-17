## About

This feature gives you the predicted ball path of the next 6 seconds.
While it accounts for the geometry of the field,
it does not account for any other objects like cars.

## Example

Use `self.ball_prediction` inside a bot's `get_output` method or a script's `handle_packet` method.
This example prints all predicted ball locations for the next 6 seconds.

```python
# ...

for ball_slice in self.ball_prediction.slices:
    self.logger.info(
        f"Ball position at {ball_slice.game_seconds} seconds: {ball_slice.physics.location}"
    )

# ...
```

## BallPrediction definition

### Simplified

```python
class PredictionSlice:
    game_seconds: float
    """
    The moment in game time that this prediction corresponds to.
    """
    physics: Physics

class BallPrediction:
    """
    A prediction of a ball's trajectory, assuming no collision with cars.
    """

    slices: Sequence[PredictionSlice]
    """
    A list of predicted states of the ball at specific times in the future, assuming no collision with cars.
    The beginning of the list is now, and the end is 6 seconds into the future.
    The prediction is made at 120 Hz, resulting in 720 entries.
    """
```

### Full

```python
class PredictionSlice:
    game_seconds: float
    """
    The moment in game time that this prediction corresponds to.
    """
    physics: Physics

    __match_args__ = (
        "game_seconds",
        "physics",
    )

    def __new__(
        cls,
        game_seconds: float = 0,
        physics: Physics = Physics(),
    ): ...
    def __init__(
        self,
        game_seconds: float = 0,
        physics: Physics = Physics(),
    ): ...
    def pack(self) -> bytes: ...
    @staticmethod
    def unpack(data: bytes) -> PredictionSlice:
        """
        :raises InvalidFlatbuffer: If the `data` is invalid for this type
        """
    def __str__(self) -> str: ...
    def __repr__(self) -> str: ...

class BallPrediction:
    """
    A prediction of a ball's trajectory, assuming no collision with cars.
    """

    slices: Sequence[PredictionSlice]
    """
    A list of predicted states of the ball at specific times in the future, assuming no collision with cars.
    The beginning of the list is now, and the end is 6 seconds into the future.
    The prediction is made at 120 Hz, resulting in 720 entries.
    """

    __match_args__ = (
        "slices",
    )

    def __new__(
        cls,
        slices: Sequence[PredictionSlice] = [],
    ): ...
    def pack(self) -> bytes: ...
    @staticmethod
    def unpack(data: bytes) -> BallPrediction:
        """
        :raises InvalidFlatbuffer: If the `data` is invalid for this type
        """
    def __str__(self) -> str: ...
    def __repr__(self) -> str: ...
```
