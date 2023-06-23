Welcome to the S&box Coroutines wiki!

If you have not worked with coroutines before we suggest you take a look at the Unity documentation found [here](https://docs.unity3d.com/2023.2/Documentation/Manual/Coroutines.html) before continuing

## Example
```cs
using Coroutines;
// Optional: You can alias the type so that it is more readable.
using CoroutineEnumerator = System.Collections.Generic.IEnumerator<Coroutines.ICoroutineStaller>

CoroutineEnumerator DoBehavior()
{
    Log.Info( "Hello!" );
    yield return new WaitForSeconds( 10 );
    Log.Info( "I waited 10 seconds" );
}

// Two options to start:
// Option A:
Coroutine.Start( DoBehavior );
// Option B:
var coroutine = DoBehavior()
Coroutine.Start( coroutine );
```