In **dddlib** aggregate roots _are_ entities and, as such, use the underlying [[entity equality]] implementation.

The only (optional) difference is when specifying the natural key of an aggregate root in the bootstrapper. In this instance it is possible to use the ```configure.AggregateRoot<T>``` method in place of the ```configure.Entity<T>``` method as demonstrated below.
```csharp
internal class Bootstrapper : dddlib.Configuration.IBootstrapper
{
    public void Bootstrap(dddlib.Configuration.IConfiguration configure)
    {
        configure.AggregateRoot<Car>()
            .ToUseNaturalKey(car => car.Registration);
    }
}
```
