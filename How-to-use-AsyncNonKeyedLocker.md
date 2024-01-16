Using AsyncNonKeyedLocker is straightforward. Usually you'd create an instance of `AsyncNonKeyedLocker` as a class member. If your class is not a singleton and you need to lock even against other instances of your class, then make sure you set it as `static`.

Example usage:
```csharp
using AsyncKeyedLock;

namespace MyNamespace
{
   class MyClass
   {
      private static AsyncNonKeyedLocker _myLock = new AsyncNonKeyedLocker(maxCount: 1);

      public async Task DoSomething(CancellationToken cancellationToken)
      {
         using (_myLock.LockAsync(cancellationToken))
         {
            ...
         }
      }

      public void DoSomethingElseSynchronously()
      {
         using (_myLock.Lock())
         {
            ...
         }
      }
   }
}
```

There are two methods with a number of overloads: **LockAsync**, which is an asynchronous method, and **Lock** which is a synchronous method. They allow for optional passing on of a `CancellationToken`, a timeout in milliseconds and a timeout setting through a `TimeSpan`. Internally this uses a `SemaphoreSlim` so for help with this parameters take a look at the overloaded methods for `WaitAsync` in [Microsoft's documentation for `SemaphoreSlim`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim).