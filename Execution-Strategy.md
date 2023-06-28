Execution strategies define a way for coroutines to tick their blocking state and continue execution. As of right now, there are two options:
* Preserve
  * Will preserve the last option used. Defaults to Tick if there was no previous option.
* Tick
  * On every game tick.
* Frame (Client only)
  * On every client game frame.
* Simulate
  * On any client's input simulation.