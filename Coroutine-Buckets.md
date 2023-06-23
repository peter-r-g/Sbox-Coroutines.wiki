Coroutine buckets are used to group multiple coroutines so that they can all be cleaned up at once. This is useful in cases of entities where you want to stop all coroutines related to an entity when it is being deleted. Coroutine buckets have all of the same methods as the static `Coroutine` class.

## Example
```cs
using Coroutines;
using Sandbox;

public class MyEntity : Entity
{
    private CoroutineBucket ThisEntityBucket { get; } = new();

    public override Spawn()
    {
        base.Spawn();

        ThisEntityBucket.Start( DoBehavior );
    }

    public override OnKilled()
    {
        base.OnKilled();

        ThisEntityBucket.StopAll();
    }

    private IEnumerator<ICoroutineStaller> DoBehavior()
    {
        while ( true )
        {
            yield return new WaitForSeconds( 1 );
            Log.Info( "I waited for a second" );
        }
    }
}
```