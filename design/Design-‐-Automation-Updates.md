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
