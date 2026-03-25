# sbcman/views — View Widgets

This package contains reusable pygame UI widgets used by the states. Widgets are owned
by individual states (created in `on_enter`, rendered in `render`) and are never
shared between states.

## Files

| File | Class | Purpose |
|------|-------|---------|
| `widgets/scrollable_list.py` | `ScrollableList` | Adaptive scrolling text list |
| `widgets/scrollable_icon_list.py` | `ScrollableIconList` | Scrollable list with icon and status columns |
| `widgets/progress_bar.py` | `ProgressBar` | Labeled progress bar with percentage |
| `widgets/version_overlay.py` | `VersionOverlay` | App version string rendered over all states |
| `widgets/__init__.py` | — | Re-exports all widget classes |

Widgets are imported as:
```python
from ..views import widgets
widgets.ScrollableList(...)
widgets.ProgressBar(...)
```

---

## ScrollableList

An adaptive list widget that **automatically hides scroll indicators when all items
fit** in the available height. It vertically centres content when no scrolling is
needed.

### Constructor

```python
ScrollableList(
    x, y,           # position
    width, height,  # bounding box
    item_height=40,
    font_size=32,
    padding=10
)
```

### Key Methods

```python
list.set_items(items: list[str], item_states: list[bool] | None)
# Recalculates layout; resets scroll offset to 0.

list.scroll_up() → bool     # moves selection up
list.scroll_down() → bool   # moves selection down
list.get_selected_item() → str | None
list.get_selected_index() → int
list.render(surface)
list.handle_event(event)    # handles KEYDOWN UP/DOWN/PAGEUP/PAGEDOWN/HOME/END
```

### Adaptive Layout Logic

`_calculate_layout_requirements()` is called whenever items change or dimensions
change:

- If `total_item_height > available_space`: scroll mode — shows scroll indicators,
  uses full height.
- If items fit: no-scroll mode — shrinks `actual_height` to content, hides scroll
  indicators, centres vertically.

This means `needs_scrolling` and `show_scroll_indicators` reflect the **current**
item set, not a fixed configuration.

### Scroll Indicators

A scrollbar is drawn on the right edge only when `needs_scrolling` is `True`.
`_render_instructions()` in `BaseState` automatically appends
`"| PageUp/Down Fast Scroll"` to the instruction text when
`scrollable_list.needs_scrolling` is `True`.

### Text Truncation

Long item strings are truncated with `"..."` using binary search to find the
maximum number of characters that fit within `width - 4*padding`.

### Visual Style

| Element | Color |
|---------|-------|
| Background | `(20, 20, 30)` |
| Border | `(100, 100, 100)` |
| Selected background | `(50, 50, 80)` |
| Normal text | `(255, 255, 255)` |
| Selected text | `(255, 255, 0)` |
| Disabled text | `(150, 150, 150)` |

---

## ScrollableIconList

Extends `ScrollableList` with two extra columns per row:

- **Icon column** (left): renders a `pygame.Surface` scaled to `icon_size × icon_size`.
  Shown as empty space if no icon surface is provided.
- **Status column** (right): renders a short status string (e.g. `"[Installed]"`,
  `"[Update]"`) in a muted colour.

### Constructor

```python
ScrollableIconList(
    x, y, width, height,
    item_height=60,
    font_size=24,
    padding=10,
    icon_size=40      # pixel size for icons
)
```

### set_items Extension

```python
list.set_items(
    items: list[str],
    item_states: list[bool],
    icons: list[pygame.Surface | None],
    status_indicators: list[str]
)
```

Icons are pre-scaled by the caller (see `DownloadState._prepare_game_icons()`).

---

## ProgressBar

Simple progress bar with an optional message label above and a percentage label below.

### Constructor

```python
ProgressBar(
    x, y,
    width,
    height=30,
    font_size=24,
    background_color=(100, 100, 100),
    progress_color=(0, 200, 0),
    text_color=(255, 255, 255)
)
```

### Usage

```python
bar.render(surface, progress=0.65, message="Downloading fish-0.1.8.whl...")
```

`progress` is clamped to `[0.0, 1.0]`. The percentage integer is rendered centred
below the bar. The message is rendered centred 30px above the bar.

`ProgressBar` is instantiated fresh each frame in `DownloadState._render_download_progress()`
rather than stored — this is intentional since its geometry depends on the current
surface size.

---

## VersionOverlay

Renders the application version string (from `sbcman/version.py`) in a small font in
the corner of the screen. It is created by `StateManager` and rendered **after** the
current state on every frame, ensuring it always appears on top.

No public API beyond construction and `render(surface)`.

---

## Updating Widget Dimensions on Resize

States that hold a `ScrollableList` must call `_update_scrollable_list_dimensions()`
at the start of `render()`. This method:

1. Checks if surface size has changed since last call (cached in
   `_last_screen_width` / `_last_screen_height`).
2. If changed: recomputes `x`, `y`, `width`, `height` on the widget and calls
   `widget._calculate_layout_requirements()`.
3. If unchanged: no-op (safe to call every frame).

---

## Adding a New Widget

1. Create `sbcman/views/widgets/{name}.py` with a class that accepts position/size
   in its constructor and exposes a `render(surface)` method.
2. Export it from `sbcman/views/widgets/__init__.py`.
3. Follow the existing visual style constants from `base_state.py`
   (`BACKGROUND_COLOR`, `TEXT_COLOR`, etc.) for consistency.
4. Add unit tests in `tests/unit/test_{name}.py` using `SDL_VIDEODRIVER=dummy`.

---

## Design Notes

- Widgets are **plain pygame drawing code** — no framework, no retained-mode tree.
  Every `render()` call redraws from scratch.
- Widgets do **not** hold a reference to the screen surface; it is passed into
  `render()` each frame. This makes them composable and testable.
- Font objects are created lazily (on first `render()`) to avoid initialising pygame
  fonts before `pygame.init()` has been called.
- `ScrollableList` uses `pygame.font.Font(None, size)` (the default pygame font) —
  no external font files are required.