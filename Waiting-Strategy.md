Waiting strategies define a way for coroutines to tick their blocking state. As of right now there are two options:
* Tick
  * Checks state on every game tick.
* Frame (Client only)
  * Checks state on every client game frame.