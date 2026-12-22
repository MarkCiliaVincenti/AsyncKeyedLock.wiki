### A key is no longer in use but is still in memory

Suppose you're processing transactions for a number of accounts and you're using the account itself as the key. Once you've finished processing the transactions for account A you notice that account A is no longer in the `ConcurrentDictionary` but is still in memory.

How come? If you're using [pooling](https://github.com/MarkCiliaVincenti/AsyncKeyedLock/wiki/How-to-use-AsyncKeyedLocker#pooling), the `AsyncKeyedLockReleaser` that's returned to the pool still has a reference to the key. This reference is replaced the next time the releaser is used. If the releaser isn't used again it could remain there for the lifetime of the locker.

Now if your account object also has a reference to all the transactions for that account, that's quite a lot to keep in memory for nothing.

In this case it's recommended to use the account ID as the key, e.g. an `int` or a `Guid`. Alternatively you can disable pooling by setting `PoolSize` to 0.

### Disposing of the same releaser twice

Suppose you've acquired a lock for account A and disposed of the releaser. In the meantime another thread has acquired a lock for account B. If you're using pooling, the releaser you were using for account A could very well be the one that's now being used for account B.

What happens if you dispose of it again? You could end up releasing the lock for account B whilst the other thread is still processing a transaction for that account!

The simplest way of avoiding this is to use a `using` statement and let it take care of disposing of the releaser.

```csharp
using (await asyncKeyedLocker.LockAsync(account.Id, cancellationToken))
{
    // process the transaction
}
```

If you need to release the lock earlier, simply end the `using` block earlier. **Do not call `Dispose()` yourself as well.**

### Exceptions thrown by GetHashCode or Equals

You may be wondering why, having already acquired a lock, you'd get an exception from `GetHashCode` or `Equals` when disposing of the releaser. Bear in mind that once a key is no longer in use, `AsyncKeyedLocker` needs to remove it from the `ConcurrentDictionary`, and in order to do so it needs to look up the key again.

In 9.0.0-alpha.9, if this lookup throws an exception even just once, subsequent requests for the same key can get stuck retrying the lookup. Specifying a timeout of 0 won't help in this case as the timeout applies to the wait on the semaphore and we haven't got that far yet.

Make sure that `GetHashCode` and `Equals` don't throw exceptions. This applies both to the key itself and to any `IEqualityComparer<TKey>` you pass on to the constructor. For example, if you need to cancel a request, pass on the `CancellationToken` to `LockAsync` as in the example above. Don't call `ThrowIfCancellationRequested()` from within your comparer.

### Interrupting a thread whilst it's waiting for a lock

If you use `Thread.Interrupt()` whilst a thread is waiting synchronously for a keyed lock, a `ThreadInterruptedException` can leave an entry in the `ConcurrentDictionary` even after the lock has been released.

If you would like to cancel the wait, use one of the overloads which accept a `CancellationToken`.

## StripedAsyncKeyedLocker

### Deadlocks when locking on two different keys

Suppose you need to transfer money from account A to account B and, having acquired a lock for account A, you now need to acquire a lock for account B.

With [striped locking](https://github.com/MarkCiliaVincenti/AsyncKeyedLock/wiki/How-to-use-StripedAsyncKeyedLocker) the two account IDs could map to the same semaphore, even if they have different hashcodes. With the default `MaxCount` of 1 and no timeout or cancellation, you'd be waiting for yourself to release the lock!

Increasing the number of stripes reduces the chances of this happening but doesn't eliminate the possibility. If you need to nest locks for different keys it's recommended to use `AsyncKeyedLocker`. Make sure you always lock the accounts in the same order, irrespective of which way the money is being transferred.

## AsyncNonKeyedLocker

### Was the request cancelled or did it time out?

If you're using one of the obsolete overloads of `LockAsync` which accept both a timeout and a `CancellationToken`, you'll get a releaser with `EnteredSemaphore` set to `false` in either case.

If you'd like to distinguish between the two, use `LockOrNullAsync`.

```csharp
using (var releaser = await _myLock.LockOrNullAsync(100, cancellationToken))
{
    if (releaser == null)
        return; // timed out

    // do whatever you need to do whilst holding the lock
}
```

In this example, if you haven't managed to acquire the lock within 100 milliseconds, `LockOrNullAsync` will return `null`, whilst if the wait is cancelled an `OperationCanceledException` will be thrown.

Please note that **the code within the `using` block will still be executed if the releaser is `null`**, hence the need to check for this.