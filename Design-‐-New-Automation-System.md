***WORK IN PROGRESS***

This document will describe the architecture for upcoming updates that will improve on the current implementation of automation for the game.

## Current Implementation

The current implementation of automation uses a dedicated entry point for the game in the file `src/auto.py`. This entry point is called with parameters indicating the difficulty level or sandbox config to use along with the filename of an automation script. The script is compiled using Python's built-in `compile` function, and passed to the `Stage` object that is created based on the provided difficulty level or sandbox config. The `Stage` object also has a `standalone` property that is set to `True`. The game is then launched on that stage directly, and the `GameManager` instance is instructed to ignore events (inputs).

The stage's `setup` method calls a private method named `_prepare_automation_script`. This method defines globals that the script will be able to access (`num_cpus`, `num_ram_pages`, `num_swap_pages`, `cpu_core_types`), then runs the compiled script using python's built-in `exec` function. At that point, the script sets a global named `scheduler`, that the stage retrieves and assigns to its `_script_callback` attribute. The `scheduler` global is an instance of a subclass of the `Scheduler` class defined in `automation/api.py`.

Each frame, the stage and stage's scene objects notify the `game_monitor` module of all important events happening in the game by calling functions such as `notify_page_swap`, `notify_process_starvation`, etc. The stage's `_process_script_events` private method is then called. That method executes `self._script_callback(game_monitor.get_events())`, which calls the scheduler's `__call__` method defined in `automation/api.py`. The method receives all game events that were registered since last frame. It updates the scheduler's internal attributes, which are basically a mirror of the game's state. After that, the scheduler's `schedule` method, which contains the actual automation logic, is called. At the end, the scheduler returns a list of actions (ex: move a process to CPU), which are finally retrieved by the stage's `_process_script_events` and executed.

## New Goals

### Primary Goals

* Implement a CLI that will allow an AI agent to play the game
* Remove the need for the client to maintain its own representation of the game's state
* Limit impacts on the automation code when implementing new features in the game (new game features should require minimal changes to the automation system)
* Make the automation system suitable for E2E tests

### Secondary Goals

* Expose a direct API to control the game without using a script or a CLI.
  * The API implementation should be decoupled from the transport layer.
  * At least TCP and Websocket should be supported for transport, and it should be possible to implement other transport protocols in the future.
* Make the API expose a text representation of the game interface and allow emulation of mouse and keyboard inputs as a more "low-level" mode of interaction with the game. This would be complementary to the "high-level" mode of the API exposing logical state and allowing to run logical actions.
* Allow control of the whole game from the main menu, not just the stage.
* Make automation also possible when running the game in a web browser.

## Current Limitations

* Stage code is tightly coupled to the automation system, which complicates maintenance as it increases the risk of breaking automation while making changes to the stage.
* Automated actions are executed synchronously as part of the game loop, which would complicate the implementation of a CLI.
* Automation script has to maintain its own representation of the game's state. This adds complexity and possibilities of bugs. It also makes automation-based E2E testing less reliable as it would test the automation client as much as the game itself.
* Automated actions and player actions sometimes take different paths in the code, which also complicates the use of automation for E2E testing.
* Only the stage can be interacted with, so complete E2E testing through the automation system is not supported.

## Phase 1 - Terminology Change and New Class Hierarchy

***Implemented.*** The current scripting system continues to work as is after this phase.

The codebase currently uses both the terms `actions` and `events` to refer to mouse and keyboard inputs. This creates ambiguities as the words `action` and `event` are also used for in-game concepts (ex: I/O events, I/O queue action, process state events, etc). Furthermore, the word `event` is used to refer both to events sent to `game_monitor` for the purpose of notifying the automation script about them, and to events sent by the automation script to perform actions in the game.

The new architecture will clearly differentiate between these concepts:

* `PlayerInput` will be the exclusive term used to refer to mouse and keyboard inputs. This involves changes to the engine code:
  * `GameEvent` will become `PlayerInput`
  * `GameEventType` will become `PlayerInputType`
  * Any use of the word `event` or `events` in the codebase to refer to player inputs will be changed to `player_input` or `player_inputs`
  * The `update` method of `GameObject` will now have a `player_inputs` argument instead of `events`. Any subclass that currently renames this parameter to `player_actions` will change it to `player_inputs` instead.
  * The source modules `engine/game_event.py` and `engine/game_event_type.py` will be renamed accordingly (`engine/player_input.py` and `engine/player_input_type.py`).
* The `PlayerInput` name was chosen over the previously considered plain `Input` name so that individual items of an inputs collection can be named `player_input` without shadowing Python's built-in `input` (which pylint flags as `W0622`). The plural/singular pair `player_inputs`/`player_input` is used uniformly across the codebase: collection parameters are `player_inputs` and single items are `player_input`.
* `Command` will refer to a logical action that can be performed by the player (ex: assign a process to a CPU, swap a page, etc). In the final architecture, there will be no distinction between human player commands and automated commands.
  * The word `action` will no longer be a formal term of this architecture. Informal uses of that word already present in the codebase (ex: `PageMouseDragAction`, `wasted_action_count`, `handle_player_action`) are legacy vocabulary unrelated to the `Command` concept and may remain as is.
* `Event` will refer either to an in-game event not necessarily triggered by the player (ex: I/O event, process termination, etc), or to internal state machine events (see [Process State Machine](./Design-‐-Process-State-Machine.md`)). The term `event` will need to always be prefixed by a context-appropriate term (ex: `io_event`, `state_event`). This includes unadorned internal occurrences: `IoQueue`'s `_event_count` and `_last_event_check_time` will become `_io_event_count` and `_last_io_event_check_time`, and the unprefixed `event` parameters of `Stage.apply_state_transition` and `Process.apply_state_transition` will become `state_event`. Other `IoQueue` members follow the same rule: the public `event_count` property is now `io_event_count`, and `wait_for_event` and `_handle_probabilistic_events` are now `wait_for_io_event` and `_handle_probabilistic_io_events`.
* `Notification` will replace `Event` to refer to information currently sent to `game_monitor`. The module's public names are now `get_notifications` and `clear_notifications` (along with the `notify_*` functions), and its internal enum is renamed `NotificationType`.

### Engine Refactor

* A new abstract class called `GameObject` has been introduced. Both `Scene` and `SceneObject` inherit from that class.
  * > Implemented by [#222](https://github.com/plbrault/youre-the-os/pull/222)
* `Scene`'s `_scene_objects` and `SceneObject`'s `_children` have been unified into `GameObject`'s `_children` private attribute and `children` public property.

### Game Monitor

* The words `event` currently used in the game monitor will become `notification`, both for the module's public and private members.
* The objects sent by the game monitor to automation scripts expose an `etype` attribute whose values come from the module's enum member names (ex: `PAGE_NEW`, `PROC_STARV`). These names, along with the other attribute names sent to scripts, are script-facing API and must not change in spelling, since scripts dispatch on them. The module's internal enum may be renamed `NotificationType`, provided its member names are unchanged.

### Stage Scripting Methods

* `_process_script_events` and `_get_script_events` will become `_process_script_commands` and `_call_script_scheduler`. `Notifications` will be sent to the script instead of `events`. Vocabulary used in the methods' code will be updated accordingly.

No change will be made to the vocabulary currently used in `automation/api.py`, the word "event" can stay in use script-side as this does not impact the game's codebase.

## Phase 2 - New Command Architecture

This phase implements the new `Command` concept explicitly, and makes the changes that are necessary to solve the problem of player commands and automated commands following two different paths.

* As defined in phase 1, `command` now refers to a logical action that can be performed by the player (ex: assign a process to a CPU, swap a page, etc), while a `PlayerInput` describes a raw mouse or keyboard input.
* This phase will refactor the game's architecture to implement the concept of commands explicitly, following the Command design pattern. Player inputs will no longer directly trigger methods on scene objects: a `player_input` with an effect on an object will first *generate* a `Command`, which will then be executed against the object.
* A new `Command` class will be introduced in the engine, symmetric to `PlayerInput`:
  * A `Command` encapsulates a request as an object. It holds a `command_type`, drawn from the pattern-specific command type enum of the intended target object, and optional `properties`, mirroring the structure of `PlayerInput`.
  * Commands whose variants are parameterized (ex: assigning a process to an efficient core) will carry their parameters in `properties` rather than defining one command type per variant.
* The following members will be added to `GameObject`:
  * A `run_command(command)` abstract method that executes a requested command on the object:
    * The method will be a thin dispatcher mapping the command's `command_type` to the object's existing behavior methods (ex: `use_cpu`, `yield_cpu`, `request_swap`, `handle_player_action`). No new game logic will be implemented inside `run_command` itself.
    * The method will silently ignore commands that are not valid for the object's current state (ex: assigning an ended process to a CPU). This no-op semantics keeps invocation uniform for callers.
  * A `command_types` abstract class property that returns an `enum` of command types that are available for this object. The `enum` is specific to the subclass. Enum values should be strings that are identical to the enum names.
* Commands should represent logical intent rather than UI mechanics. In this phase, `Process` will keep a `TOGGLE_ON_CPU` command type as a convenience command matching the current toggle-on-click behavior; whether to split it into distinct `ASSIGN_TO_CPU` and `REMOVE_FROM_CPU` command types will be reconsidered when the public API is designed. The translation from a specific player input (ex: left click, right click, drag) to the appropriate command is the responsibility of the object's `update` method.
* These changes are made to `GameObject` instead of `SceneObjects`, as a scene can also define commands (ex: "show the in-game menu").
* All scenes and scene objects will have to implement the `run_command` method and the `command_types` property.
* The `update` method of all scenes and scene objects will need to be changed to construct a `Command` (translating raw `player_inputs` where necessary) and call `run_command` for every `player_input` that should trigger a command.
* The `_process_script_commands` method of class `Stage` needs to be updated to construct `Command` objects from the commands returned by the script and forward them to `run_command`, instead of processing commands directly.
* Two notes on the pattern's roles: in this phase, the receiver executes commands on itself, so no separate command object class exists; the invoker role is only introduced in Phase X with `propagate_command`, which routes a `Command` to the intended target in the object tree.

## Phase 3 - Public State and View Refactor

This phase will implement a unified interface to access game objects' public state. The same interface will be used both by the game's UI and the future API.

* The following attributes will be added to `GameObject`:
  * An abstract `state_dict` property that returns a dictionary describing the current public state of the object
  * An abstract `attr_dict` property that returns a dictionary containing public attributes of the object
    * The difference between `state_dict` and `attr_dict` is that `state_dict` changes throughout the object's life-cycle while `attr_dict` is static (ex: a process' `PID` is part of its `attr_dict`, not its `state_dict`). `attr_dict` provides "logical" identification for the object other than the `object_id`.
* `SceneObject` already has a `view_vars` property that exposes a dictionary containing extra information needed by the object's view. The current implementation for this property will remain as is.
* The `Drawable` class will be renamed to `View` as it has no other use than defining a scene object's view.
* The following changes will be made to views:
  * All views will be refactored to not hold a reference to the corresponding scene object anymore. They will instead receive the `state_dict`, `attr_dict` `view_vars` dictionaries. In the future, this change will organically ensure that all information that is exposed to a human player will also be exposed to the API.
  * The constructor will receive an `attr_dict` parameter
  * The `draw` method will receive `state_dict` and `view_vars`
* All scene objects will need to be updated to accommodate the changes described above.
  * In some cases, this will involve more important changes that will require more thorough design on a per-object basis. For example, `ProcessView` currently accesses `self._process.cpu.process_happiness_ms`, which will need to be addressed in the new architecture.
* In the case of `Scene`, its `state_dict` and `attr_dict` dictionaries will probably be empty for now, but will be useful in the future to communicate scene metadata to the API (ex: current difficulty level).

## Phase 4 - Serialization of Game State

* `GameObject` needs a new `object_id` property that returns a unique identifier for the object. The value returned could probably be that of `id(self)`, but the actual implementation of `object_id` is irrelevant and the API should make no guarantee on the format or even the return type of `object_id`.
* Add an abstract `serialize` method to `GameObject`. This method returns a dictionary.
* `Scene`'s implementation of `serialize` should return a dictionary in the following format:

```python
{
  "object_id": <object_id>,
  "object_type": <classname>,
  "attrs": <attrs_dict>,
  "state": <state_dict>,
  "available_commands": [<command_type_string>, ...]
  "children": [<serialized_scene_object>, ...],
}
```

* Ideally, `available_commands` should reflect the validity of each command at the time of serialization (ex: a blocked process cannot be assigned to a CPU), so that an automation client can meaningfully choose among them.
* `SceneObject`'s implementation of `serialize` should return a dictionary in the same format, but with a `view_vars` key added.
* `GameManager` needs to expose a `get_serialized_game_state` method. This method should return a dictionary in this format:

```python
{
  "current_scene": <serialized_scene>
}
```

## Phase X

***This is currently unstructured and incomplete. Architecture changes that are not needed for previous phases were moved here.***

* `GameObject` will also have:
  * A `propagate_command(target, command)` method. `target` is an object ID and `command` is a `Command` object (defined in Phase 2). The method either calls `run_command` if the target is `self`, or `propagate_command` to each object in `children` if the target is another object. If the target is not `self` and the object has no child, the command is dropped. This allows to recursively propagate the command in the object tree until it reaches its target.
