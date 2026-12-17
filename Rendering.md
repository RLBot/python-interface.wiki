## About

Rendering allows you to draw objects on screen,
which can make debugging and testing your bot much easier.
For example, you could draw the predicted ball path, or draw where the bot wants to go.

## The basics

The renderer object is available as `self.renderer` in `Bot`, `Script`, and `Hivemind`.
Each time you want to render something, start with `self.renderer.begin_rendering()`
and end with `self.renderer.end_rendering()`.
The rendering code goes between `begin_rendering()` and `end_rendering()`.
Let's take a look at an example:

```python
from rlbot.flat import ControllerState, GamePacket
from rlbot.managers import Bot


class RenderingTutorial(Bot):
    def get_output(self, packet: GamePacket) -> ControllerState:
        self.renderer.begin_rendering()
        # Screen-space coordinates: 0.0 to 1.0
        self.renderer.draw_rect_2d(0.01, 0.02, 0.1, 0.1, self.renderer.black)
        self.renderer.end_rendering()

        return ControllerState()
```

We can see here that upon every call of `get_output`, the on-screen drawings get updated.
In this example, the `draw_rect_2d` method is used.

By default, 2D coordinates are in screen space, where `0.1` is 10% of the screen width or height.
Call `self.renderer.set_resolution(1920, 1080)` to use pixel coordinates instead.
Use `with self.renderer.context(...)` if you want `begin_rendering` and `end_rendering` to be called automatically:

```python
with self.renderer.context("my_group", self.renderer.red):
    self.renderer.draw_line_3d(start, end)
```

Rendering has no effect when `self.renderer.can_render` is `False`.
Call `self.update_rendering_status(True)` to request rendering when rendering is disabled by default (`OffByDefault`).
This has no effect when rendering is set to `AlwaysOff`.

## Rendering a large amount

If you try rendering a lot of things at once, you will start to notice this message:
`Too many bytes sent this tick, skipping message`

There are a few ways to get around this.

1. **Reduce the amount of things you are rendering.**
  This is the most straightforward way to reduce the amount of bytes sent.
  If you're rendering all 720 ball prediction slices, try only rendering 1 of 4 slices or so.
2. **Use the `renderer.draw_polyline_3d` method.**
  This method more efficiently sends a large amount of points to be drawn in a continuous line.
3. **Avoid drawing every frame.**
  If you only need to draw something once, don't draw it every frame.
  When calling `begin_rendering`, you can pass in a `group_id` string.
  By default, the group id is just `"default"`.
  _Old renders are only cleared when a new render with the same group id is sent._
  Using this, you can send parts of your render every frame,
  and that render will persist until the match ends
  (or a new render from the same process gets sent with the same group id).
  Use `self.renderer.clear_render_group(group_id)` to clear one group, or `self.renderer.clear_all_render_groups()` to clear all groups owned by this agent.

## The methods of renderer

### renderer.create_color and other colors

```python
def create_color(red: int, green: int, blue: int, alpha: int = 255) -> Color: ...
```

- `red`, `green`, `blue`, and `alpha` are integers between `0` and `255`.

This is used for creating colors that you can use for the other methods that draw on screen.
The renderer also has various attributes that give you the most common colors:

```python
renderer.transparent
renderer.black
renderer.white
renderer.grey
renderer.gray
renderer.blue
renderer.red
renderer.green
renderer.lime
renderer.yellow
renderer.orange
renderer.cyan
renderer.pink
renderer.purple
renderer.teal
```

You can create a color from HSV values with `create_color_hsv`:

```python
def create_color_hsv(hue: float, saturation: float, value: float) -> Color: ...
```

- `hue`, `saturation`, and `value` are between `0` and `1`.

Lastly, there's the team_color method.
Using this your bot renders with different colors depending on which team it is on.

```python
def team_color(team: int, alt_color: bool = False) -> Color: ...
```

- `team`: Index of a team (0 for blue, 1 for orange)
- `alt_color`: (Optional, False by default) If True, the alternate team color will be used.

### renderer.draw_rect_2d

```python
def draw_rect_2d(
    self,
    x: float,
    y: float,
    width: float,
    height: float,
    color: Color | None = None,
    h_align: TextHAlign = TextHAlign.Left,
    v_align: TextVAlign = TextVAlign.Top,
): ...
```

- `x`, `y`: The position of the rectangle. Range is from `0` to `1` by default.
  `(0, 0)` is the top left corner of the screen.
- `width`, `height`: The size of the rectangle. Range is from `0` to `1` by default.
- `color`: (Optional) The color of the rectangle. Uses the default color when `None`.
- `h_align`: (Optional) The horizontal alignment of the rectangle. Default is `Left`.
- `v_align`: (Optional) The vertical alignment of the rectangle. Default is `Top`.

Use `renderer.set_resolution(width, height)` to use pixel coordinates.

### renderer.draw_string_2d

```python
def draw_string_2d(
    self,
    text: str,
    x: float,
    y: float,
    scale: float,
    foreground: Color | None = None,
    background: Color | None = None,
    h_align: TextHAlign = TextHAlign.Left,
    v_align: TextVAlign = TextVAlign.Top,
): ...
```

- `x`, `y`: The position of the text. Range is from `0` to `1` by default.
  `(0, 0)` is the top left corner of the screen.
- `scale`: The size of the text. `1` is the "normal" size.
- `foreground`: (Optional) The color of the text. Uses the default color when `None`.
- `background`: (Optional) The color of the background of the text.
  A `None` background is transparent.
- `h_align`: (Optional) The horizontal alignment of the text. Default is `Left`.
- `v_align`: (Optional) The vertical alignment of the text. Default is `Top`.

Use `renderer.set_resolution(width, height)` to use pixel coordinates.

### renderer.draw_rect_3d

```python
def draw_rect_3d(
    self,
    anchor: RenderAnchor | BallAnchor | CarAnchor | Vector3,
    width: float,
    height: float,
    color: Color | None = None,
    h_align: TextHAlign = TextHAlign.Left,
    v_align: TextVAlign = TextVAlign.Top,
): ...
```

- `anchor`: The position of the rectangle.
  Can be a `RenderAnchor`, `BallAnchor`, `CarAnchor`, or `Vector3`.
- `width`, `height`: The screen-space size of the rectangle. Range is from `0` to `1` by default.
  The size does not change with distance from the camera.
- `color`: (Optional) The color of the rectangle. Uses the default color when `None`.
- `h_align`: (Optional) The horizontal alignment of the rectangle. Default is `Left`.
- `v_align`: (Optional) The vertical alignment of the rectangle. Default is `Top`.

Use `renderer.set_resolution(width, height)` to use pixel coordinates.

### renderer.draw_string_3d

```python
def draw_string_3d(
    self,
    text: str,
    anchor: RenderAnchor | BallAnchor | CarAnchor | Vector3,
    scale: float,
    foreground: Color | None = None,
    background: Color | None = None,
    h_align: TextHAlign = TextHAlign.Left,
    v_align: TextVAlign = TextVAlign.Top,
): ...
```

- `text`: The text to draw.
- `anchor`: The position of the text.
  Can be a `RenderAnchor`, `BallAnchor`, `CarAnchor`, or `Vector3`.
- `scale`: The size of the text. `1` is the "normal" size.
  Characters are 20 pixels tall and 10 pixels wide when `scale` is `1.0`.
- `foreground`: (Optional) The color of the text. Uses the default color when `None`.
- `background`: (Optional) The color of the background of the text.
  A `None` background is transparent.
- `h_align`: (Optional) The horizontal alignment of the text. Default is `Left`.
- `v_align`: (Optional) The vertical alignment of the text. Default is `Top`.

### renderer.draw_line_3d

```python
def draw_line_3d(
    self,
    start: RenderAnchor | BallAnchor | CarAnchor | Vector3,
    end: RenderAnchor | BallAnchor | CarAnchor | Vector3,
    color: Color | None = None,
): ...
```

- `start`: The start of the line.
  Can be a `RenderAnchor`, `BallAnchor`, `CarAnchor`, or `Vector3`.
- `end`: The end of the line.
  Can be a `RenderAnchor`, `BallAnchor`, `CarAnchor`, or `Vector3`.
- `color`: (Optional) The color of the line. Uses the default color when `None`.

### renderer.draw_polyline_3d

```python
def draw_polyline_3d(
    self,
    points: Sequence[Vector3],
    color: Color | None = None,
): ...
```

- `points`: A list of `Vector3`s that make up the polyline.
- `color`: (Optional) The color of the polyline. Uses the default color when `None`.

### Other renderer methods

- `set_resolution(screen_width, screen_height)`: Change 2D coordinates from screen-space `0..1` to pixels.
- `set_default_color(color)`: Set the color used by draw calls that do not provide a color.
- `context(group_id="default", default_color=None)`: Context manager that calls `begin_rendering` and `end_rendering`.
- `clear_render_group(group_id="default")`: Clear one render group.
- `clear_all_render_groups()`: Clear all render groups owned by this agent.
- `is_rendering() -> bool`: Return `True` when a render group is open.
- `draw(render)`: Add a flatbuffer render message to the current render group.
- `can_render`: `True` when this agent can render.
- `update_rendering_status(status, index=None, is_bot=True)`: Request a render status change.
