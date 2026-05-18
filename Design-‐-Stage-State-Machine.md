# Stage States and Transitions

This document describes the state machine replacing the current flag-based stage completion logic (`_stage_victory`, `_stage_defeat`, `_stage_completed`, `_stage_completed_time`, `_stage_completion_action_executed`) in class `Stage`.

## Enums

Define two enums in `scenes/stage.py`, following the same pattern as `ProcessState` and `StateEvent` in `scene_objects/process.py`:

- **`StageState`** — the possible states of a stage: `STARTING`, `PLAYING`, `AWAITING_VICTORY`, `AWAITING_DEFEAT`, `VICTORY`, `DEFEAT`, `ENDED`.
- **`StateEvent`** — the events that trigger transitions between states: `START`, `VICTORY_DETECTED`, `DEFEAT_DETECTED`, `PROCESSES_SETTLED`, `DELAY_ELAPSED`.

Both enums should use `auto()` for their values, same as `ProcessState` and `StateEvent`.

## Possible Transitions

Transitions are expressed using the following format:

`START_STATE` -> `EVENT_NAME` -> `NEW_STATE`

- `STARTING` -> `START` -> `PLAYING`

- `PLAYING` -> `VICTORY_DETECTED` -> `AWAITING_VICTORY`
- `PLAYING` -> `DEFEAT_DETECTED` -> `AWAITING_DEFEAT`

- `AWAITING_VICTORY` -> `PROCESSES_SETTLED` -> `VICTORY`
- `AWAITING_DEFEAT` -> `PROCESSES_SETTLED` -> `DEFEAT`

- `VICTORY` -> `DELAY_ELAPSED` -> `ENDED`
- `DEFEAT` -> `DELAY_ELAPSED` -> `ENDED`

Note: `ENDED` has no outgoing transitions. Any event applied in this state must be silently ignored, as with `ProcessState.ENDED`.

## State Machine Mechanism

The state machine should follow the same pattern as the `Process` class:

- A class attribute `_state_transitions` maps each `StageState` to a dict of valid `StateEvent` → `StageState` transitions, derived from the transition table above.
- An `apply_state_transition(self, event: StateEvent)` method looks up the current state and event in `_state_transitions`. If the transition is valid, update `_state` to the new state and set `_last_state_change_time = self._last_update_time`. If invalid (event not valid for the current state), silently ignore it — no error should be raised. This follows the same pattern as `Process.apply_state_transition`.
- A read-only `state` property exposes `self._state`.
- `StageState` should be accessible as `Stage.StageState`, same pattern as `Process.ProcessState`.

## `update()` Method Behavior by State

The `update()` method should dispatch behavior based on `self._state`. Before dispatching, it must set `self._last_update_time = current_time` so that `_last_update_time` is up-to-date when `apply_state_transition` is called.

### In `STARTING`

Call `on_start()`, then transition to `PLAYING` via `apply_state_transition(StateEvent.START)`. After transitioning, fall through to the `PLAYING` logic on the same frame so that the first frame of gameplay is not skipped.

### In `PLAYING`

Process script events, update all scene objects, then check victory/defeat conditions: call `check_victory(current_time)` first, and if it returns `True`, apply `StateEvent.VICTORY_DETECTED`. Otherwise, call `check_defeat(current_time)`, and if it returns `True`, apply `StateEvent.DEFEAT_DETECTED`. Victory is checked before defeat so that if both conditions are true on the same frame, victory takes precedence (preserving existing behavior).

### In `AWAITING_VICTORY` or `AWAITING_DEFEAT`

Update all scene objects (so animations can complete), then check if all processes have settled. If no process is in motion (`not self._process_manager.any_process_in_motion`), apply `StateEvent.PROCESSES_SETTLED`. Do not process script events.

### In `VICTORY`

Wait until `current_time - _last_state_change_time > ONE_SECOND`, then call `on_victory()` and transition to `ENDED` via `apply_state_transition(StateEvent.DELAY_ELAPSED)`. Do not update scene objects or process script events.

### In `DEFEAT`

Wait until `current_time - _last_state_change_time > ONE_SECOND`, then call `on_defeat()` and transition to `ENDED` via `apply_state_transition(StateEvent.DELAY_ELAPSED)`. Do not update scene objects or process script events.

### In `ENDED`

Do nothing.

## State Descriptions

### `STARTING`

The initial state. On the first call to `update()`, the `on_start()` hook method is called, then the stage transitions to `PLAYING`.

The `on_start()` method is empty by default and is intended to be overridden by subclasses. A common use case is opening a modal (e.g., to explain the stage's objectives). Because modals are the top context in the scene manager, the stage will not receive further `update()` calls until the modal is closed, effectively pausing the game while the modal is displayed.

### `PLAYING`

Normal gameplay. On each call to `update()`, the stage processes script events, updates all scene objects, and checks victory/defeat conditions.

### `AWAITING_VICTORY`

Victory has been detected, but some processes are still in motion (animating to their final positions). On each call to `update()`, the stage still updates all scene objects so that animations can complete. Once no process is in motion, transition to `VICTORY`.

Note: once the stage enters `AWAITING_VICTORY`, the victory outcome is locked in. `check_victory()` is not called again, even if the condition were to become false.

### `AWAITING_DEFEAT`

Defeat has been detected, but some processes are still in motion. Same behavior as `AWAITING_VICTORY`: scene objects are still updated, and once no process is in motion, transition to `DEFEAT`.

### `VICTORY`

All processes have settled after a victory. The stage waits for a 1-second delay (preserving existing behavior), then calls `on_victory()` and transitions to `ENDED`. During this state, scene objects are **not** updated and script events are **not** processed — `update()` only tracks the delay.

### `DEFEAT`

All processes have settled after a defeat. Same as `VICTORY`: the stage waits for a 1-second delay, then calls `on_defeat()` and transitions to `ENDED`. Scene objects are **not** updated and script events are **not** processed.

### `ENDED`

The stage is done. `update()` does nothing. This state is reached after either `on_victory()` or `on_defeat()` has been called.

## Hook Methods

### `on_start()`

Called once when the stage is in the `STARTING` state (on the first call to `update()`). Empty by default. Override in a subclass to implement start-of-stage behavior, such as opening a modal.

### `on_victory()`

Called after the 1-second delay in the `VICTORY` state, before transitioning to `ENDED`. Empty by default. Override in a subclass to implement victory behavior.

### `on_defeat()`

Called after the 1-second delay in the `DEFEAT` state, before transitioning to `ENDED`. The default implementation opens a `GameOverDialog` modal. Override in a subclass to implement a different defeat behavior.

## Reset Behavior

When `reset()` is called (typically to restart after defeat), the stage transitions back to `STARTING` by resetting `_state` to `StageState.STARTING` in `setup()`. This allows `on_start()` to fire again on the next `update()` call.

The `setup()` method should also reset `_last_state_change_time` to `None`.

## Existing Properties and Methods

### `stage_completed` property

Should return `True` when the state is `VICTORY`, `DEFEAT`, or `ENDED`. Should return `False` for any other state.

This preserves the current semantics where `stage_completed` means "the outcome is determined and processes have settled," not merely "the outcome has been detected."

## Replaced Attributes

The following private attributes in class `Stage` should be removed and replaced by `_state` (of type `StageState`) and `_last_state_change_time` (of type `int | None`):

- `_stage_victory` — no longer needed; the state machine tracks whether the outcome is victory-related.
- `_stage_defeat` — no longer needed; the state machine tracks whether the outcome is defeat-related.
- `_stage_completed` — replaced by the `stage_completed` property.
- `_stage_completed_time` — replaced by `_last_state_change_time`.
- `_stage_completion_action_executed` — no longer needed; once in `ENDED`, the hook cannot fire again.

## New Attributes

- `_state` — of type `StageState`, initialized to `StageState.STARTING` in both `__init__` and `setup()`.
- `_last_update_time` — of type `int`, initialized to `0` in both `__init__` and `setup()`. Set to `current_time` at the start of each `update()` call, before any state logic runs. This follows the same pattern as `Process._last_update_time`.
- `_last_state_change_time` — of type `int | None`, initialized to `None` in both `__init__` and `setup()`. Automatically set to `_last_update_time` by `apply_state_transition` whenever a state transition occurs.
