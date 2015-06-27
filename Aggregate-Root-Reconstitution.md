In **dddlib** the act of reconstituting and aggregate root requires an uninitialized instance of the aggregate root in order to apply the saved state. This can be achieved by following the steps below.

First, add a protected internal default constructor to the aggregate root:
```csharp
public class Vehicle : dddlib.AggregateRoot
{
    // used for reconstitution only
    protected internal Vehicle()
    {
    }

    public Vehicle(string registration)
    {
        this.Registration = registration;
    }

    [dddlib.NaturalKey]
    public string Registration { get; private set; }
}
```
Then, configure reconstitution for that aggregate root in the [[bootstrapper]]:
```csharp
internal class Bootstrapper : dddlib.Configuration.IBootstrapper
{
    public void Bootstrap(dddlib.Configuration.IConfiguration configure)
    {
        configure.AggregateRoot<Vehicle>()
            .ToReconstituteUsing(() => new Vehicle());
    }
}
```
Aggregate root reconstitution is never used without persistence. However, aggregate root reconstitution should always be defined in order to support [domain model reuse](./Concepts#domain-model-reuse).