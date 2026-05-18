# Stage States and Transitions

This document describes the state machine replacing the current flag-based stage completion logic (`_stage_victory`, `_stage_defeat`, `_stage_completed`, `_stage_completed_time`, `_stage_completion_action_executed`) in class `Stage`.

A stage has the following possible states:

- `STARTING`
- `PLAYING`
- `AWAITING_VICTORY`
- `AWAITING_DEFEAT`
- `VICTORY`
- `DEFEAT`
- `POST_VICTORY`
- `POST_DEFEAT`

Below are the possible transitions between states. Transitions are expressed using the following format:

`START_STATE` -> `EVENT_NAME` -> `NEW_STATE`

## Possible Transitions

- `STARTING` -> `START` -> `PLAYING`

- `PLAYING` -> `VICTORY_DETECTED` -> `AWAITING_VICTORY`
- `PLAYING` -> `DEFEAT_DETECTED` -> `AWAITING_DEFEAT`

- `AWAITING_VICTORY` -> `PROCESSES_SETTLED` -> `VICTORY`
- `AWAITING_DEFEAT` -> `PROCESSES_SETTLED` -> `DEFEAT`

- `VICTORY` -> `DELAY_ELAPSED` -> `POST_VICTORY`
- `DEFEAT` -> `DELAY_ELAPSED` -> `POST_DEFEAT`

## State Descriptions

### `STARTING`
The initial state. On the first call to `update()`, the `on_start()` hook method is called, then the stage transitions to `PLAYING`.

The `on_start()` method is empty by default and is intended to be overridden by subclasses. A common use case is opening a modal (e.g., to explain the stage's objectives). Because modals are the top context in the scene manager, the stage will not receive further `update()` calls until the modal is closed, effectively pausing the game while the modal is displayed.

### `PLAYING`
Normal gameplay. On each call to `update()`, the stage processes script events, updates all scene objects, and checks victory/defeat conditions:

- If `check_victory()` returns `True`, transition to `AWAITING_VICTORY`.
- Otherwise, if `check_defeat()` returns `True`, transition to `AWAITING_DEFEAT`.

Victory is checked before defeat so that if both conditions are true on the same frame, victory takes precedence (preserving existing behavior).

### `AWAITING_VICTORY`
Victory has been detected, but some processes are still in motion (animating to their final positions). On each call to `update()`, the stage still updates all scene objects so that animations can complete. Once no process is in motion, transition to `VICTORY`.

Note: once the stage enters `AWAITING_VICTORY`, the victory outcome is locked in. `check_victory()` is not called again, even if the condition were to become false.

### `AWAITING_DEFEAT`
Defeat has been detected, but some processes are still in motion. Same behavior as `AWAITING_VICTORY`: scene objects are still updated, and once no process is in motion, transition to `DEFEAT`.

### `VICTORY`
All processes have settled after a victory. The stage waits for a 1-second delay (preserving existing behavior) before calling `on_victory()` and transitioning to `POST_VICTORY`. During this state, scene objects are **not** updated and script events are **not** processed — the `update()` method only tracks the delay.

### `DEFEAT`
All processes have settled after a defeat. Same as `VICTORY`: the stage waits for a 1-second delay before calling `on_defeat()` and transitioning to `POST_DEFEAT`. Scene objects are **not** updated and script events are **not** processed.

### `POST_VICTORY`
`on_victory()` has been called. The stage is done. `update()` does nothing.

### `POST_DEFEAT`
`on_defeat()` has been called. The stage is done. `update()` does nothing.

## Hook Methods

### `on_start()`
Called once when the stage enters the `STARTING` state (i.e., on the first call to `update()`). Empty by default. Override in a subclass to implement start-of-stage behavior, such as opening a modal.

### `on_victory()`
Called once when the stage transitions from `VICTORY` to `POST_VICTORY` (after the 1-second delay). Empty by default. Override in a subclass to implement victory behavior.

### `on_defeat()`
Called once when the stage transitions from `DEFEAT` to `POST_DEFEAT` (after the 1-second delay). The default implementation opens a `GameOverDialog` modal. Override in a subclass to implement a different defeat behavior.

## Reset Behavior

When `reset()` is called (typically to restart after defeat), the stage transitions back to `STARTING`. This allows `on_start()` to fire again on the next `update()` call.

## Existing Properties and Methods

### `stage_completed` property
Should return `True` when the state is `VICTORY`, `DEFEAT`, `POST_VICTORY`, or `POST_DEFEAT`. Should return `False` for `STARTING`, `PLAYING`, `AWAITING_VICTORY`, and `AWAITING_DEFEAT`.

This preserves the current semantics where `stage_completed` means "the outcome is determined and processes have settled," not merely "the outcome has been detected."

## Replaced Attributes

The following private attributes in class `Stage` should be removed and replaced by a single `_state` attribute of type `StageState`:

- `_stage_victory`
- `_stage_defeat`
- `_stage_completed`
- `_stage_completed_time`
- `_stage_completion_action_executed`

The `_stage_completed_time` logic is absorbed into the `VICTORY` and `DEFEAT` states: when entering either state, the current time is recorded (as `_completion_time` or similar), and the 1-second delay is computed relative to that timestamp.