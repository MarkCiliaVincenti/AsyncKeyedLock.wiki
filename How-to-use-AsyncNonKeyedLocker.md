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

