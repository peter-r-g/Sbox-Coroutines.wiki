NOTE: This page applies to the library during the entity system. This will be re-written eventually.

Execution strategies define a way for coroutines to tick their blocking state and continue execution. As of right now, there are two options:
* Preserve
  * Will preserve the last option used. Defaults to Tick if there was no previous option.
* Tick
  * On every game tick.
* Frame (Client only)
  * On every client game frame.
* Simulate
  * On any client's input simulation.

### Simulate
When it comes to the `Simulate` strategy, you will need to invoke `Coroutine.Simulate( IClient )` in your games simulate method. If you do not do this, no coroutines with the `Simulate` strategy will be updated.
You can access the client that is currently being simulated with `Coroutine.SimulatedClient`.