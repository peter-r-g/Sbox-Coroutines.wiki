## WaitForFrames
Pauses a coroutine for a specified amount of frames. This can only be used on the client side.
```cs
yield return new WaitForFrames( 5 ) // Waits for five frames.
```
## WaitForNextFrame
Pauses a coroutine until the next frame. This can only be used on the client side.
```cs
yield return new WaitForNextFrame() // Waits until the next frame.
```
## WaitForTicks
Pauses a coroutine for a specified amount of ticks.
```cs
yield return new WaitForTicks( 10 ) // Waits for ten ticks.
```
## WaitForNextTick
Pauses a coroutine until the next tick.
```cs
yield return new WaitForNextTick() // Waits until the next tick.
```
## WaitForNextFrameOrTick
Pauses a coroutine until the next frame or tick. This will prefer frame and fall back on tick when it is not available.
```cs
yield return new WaitForNextFrameOrTick() // Waits until the next frame, if this is the server then it will wait for next tick.
```
## WaitForNextSimulate
Pauses a coroutine until the next input simulation of a client.
```cs
yield return new WaitForNextSimulate( Game.LocalClient ) // Waits for the local clients next input simulation.
```
## WaitForSeconds
Pauses a coroutine until a specified amount of seconds have passed.
This is affected by `Game.TimeScale`.
```cs
yield return new WaitForSeconds( 3 ) // Waits three seconds multiplied by time scale.
```
## WaitForRealSeconds
Pauses a coroutine until a specified amount of seconds have passed.
This is not affected by `Game.TimeScale`.
```cs
yield return new WaitForSeconds( 3 ) // Waits three seconds.
```
## WaitUntil
Pauses a coroutine until a method returns true.
```cs
yield return new WaitUntil( () => Random.Shared.Next( 1, 10 ) < 3 ) // Waits until the random number becomes less than three.
```
## WaitForCoroutine
Pauses a coroutine until another coroutine is completed.
```cs
yield return new WaitForCoroutine( Coroutine.Start( SomeOtherCoroutine ) ) // Waits until `SomeOtherCoroutine` completes.
```
## WaitForTask
Pauses a coroutine until an asynchronous task completes.
```cs
var task = GetTask();
yield return new WaitForTask( task );

async Task GetTask()
{
  await GameTask.Delay( 10000 );
}
```
## Custom
You can define your own stallers by creating a type that implements `ICoroutineStaller`.