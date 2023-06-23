## WaitForFrames
Pauses a coroutine for a specified amount of frames. This can only be used on the client side.
## WaitForNextFrame
Pauses a coroutine until the next frame. This can only be used on the client side.
## WaitForTicks
Pauses a coroutine for a specified amount of ticks.
## WaitForNextTick
Pauses a coroutine until the next tick.
## WaitForSeconds
Pauses a coroutine until a specified amount of seconds have passed.
This is affected by `Game.TimeScale`.
## WaitForRealSeconds
Pauses a coroutine until a specified amount of seconds have passed.
This is not affected by `Game.TimeScale`.
## WaitUntil
Pauses a coroutine until a method returns true.
## WaitForCoroutine
Pauses a coroutine until another coroutine is completed.

## Custom
You can define your own stallers by creating a type that implements `ICoroutineStaller`.