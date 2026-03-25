# sbcman/core — Application Lifecycle & State Management

This package contains the three components that orchestrate the entire application:
`Application` (startup/shutdown), `GameLoop` (the pygame tick loop), and `StateManager`
(the state machine).

## Files

| File | Class | Purpose |
|------|-------|---------|
| `application.py` | `Application` | Startup lifecycle orchestrator |
| `game_loop.py` | `GameLoop` | The main `while running` pygame loop |
| `state_manager.py` | `StateManager` | State machine: owns all states, routes events/update/render |

---

## Startup Sequence

```
main.py
  └─ Application(AppPaths).run()
        ├─ _detect_hardware()
        │     └─ HardwareDetector().get_config() → hw_config dict
        ├─ _initialize_pygame()
        │     └─ pygame.init(), set display mode from hw_config["display"]
        ├─ _initialize_components()
        │     ├─ _ensure_data_directories()
        │     ├─ ConfigManager(hw_config, app_paths)
        │     ├─ GameLibrary(config, hw_config, app_paths)
        │     ├─ InputHandler(hw_config, app_paths)
        │     └─ StateManager(screen, hw_config, config, game_library,
        │                     input_handler, app_paths)
        │           └─ _initialize_states() → pre-instantiates all 7 states
        │           └─ change_state("menu")  ← sets initial state
        └─ _run_game_loop()
              └─ GameLoop().run(state_manager, clock, fps_target)
```

On shutdown, `Application._shutdown()` saves the game library and config, then calls
`pygame.quit()`.

---

## GameLoop

`GameLoop.run()` executes the canonical pygame loop until the application exits:

```
while running:
    dt = clock.tick(target_fps) / 1000.0   # seconds
    events = pygame.event.get()
    if QUIT in events → stop
    state_manager.handle_events(events)
    state_manager.update(dt)
    state_manager.render(screen)
    pygame.display.flip()
```

`dt` (delta time in seconds) is passed to every `state.update(dt)` call so animations
and timers are frame-rate independent.

---

## StateManager

### State Registration

All states are pre-instantiated once in `_initialize_states()` and stored in
`self.states: Dict[str, BaseState]`. The full set:

| Key | Class |
|-----|-------|
| `menu` | `MenuState` |
| `game_list` | `GameListState` |
| `download` | `DownloadState` |
| `settings` | `SettingsState` |
| `playing` | `PlayingState` |
| `update` | `UpdateState` |
| `install_settings` | `InstallSettingsState` |

### State Transitions

- **`change_state(name)`** — calls `current_state.on_exit()`, then
  `new_state.on_enter(previous_state)`. Clears the state stack.
- **`push_state(name)`** — pushes current state onto a stack, then calls
  `change_state`. Used for overlays (e.g. pause menus) that should return to
  the previous state.
- **`pop_state()`** — exits current state, restores top of stack, calls
  `on_enter(None)` on the restored state.

### Shared Data Between States

`StateManager` acts as a lightweight shared data bus between states. Currently:
- `state_manager.selected_game` — set by `GameListState` before transitioning to
  `PlayingState`; cleared by `PlayingState.on_exit()`.

If new cross-state data is needed, add a property to `StateManager` rather than
passing it through constructors.

### Version Overlay

`StateManager` owns a `VersionOverlay` widget and renders it **after** the current
state in every `render()` call, so it always appears on top regardless of which state
is active.

---

## Adding a New State

1. Create `sbcman/states/{name}_state.py` extending `BaseState` (see
   [`sbcman/states/CLAUDE.md`](../states/CLAUDE.md)).
2. Import and instantiate it in `StateManager._initialize_states()`:
   ```python
   from ..states.my_state import MyState
   self.states["my_state"] = MyState(self)
   ```
3. Transition to it from another state:
   ```python
   self.state_manager.change_state("my_state")
   ```
4. Add unit tests in `tests/unit/test_my_state.py`.

---

## Design Notes

- `Application` is intentionally thin — it only sequences calls and holds references.
  All real logic lives in the components it creates.
- `GameLoop` is a separate class (not a method of `Application`) so it can be tested
  and replaced independently.
- States are never re-instantiated after startup; `on_enter` / `on_exit` handle
  per-activation setup and teardown.
- The `screen` surface is created once in `Application._initialize_pygame()` and
  passed to `StateManager`, which shares it with all states via `BaseState.screen`.