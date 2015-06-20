In **dddlib**, aggregate roots _are_ entities and, as such, use the underlying [[entity lifecycle management]] implementation.

However, if the aggregate root is written to make use of [[aggregate root event application]] then it is possible to defer responsibility for lifecycle management to the base class. In the example below, calling the ```Scrap``` method more than once will throw a [[business exception]]. This happens because in this mode the aggregate root tracks changes in the form of events and knows not to apply any changes if the lifecycle has ended.

```csharp
public class Car : dddlib.AggregateRoot
{
    public Car(string registration)
    {
        // business logic goes here...
        this.Apply(new CarRegistered { Registration = registration });
    }

    [dddlib.NaturalKey]
    public string Registration { get; private set; }

    public void Scrap()
    {
        this.Apply(new CarScrapped { Registration = this.Registration });
    }

    private void Handle(CarRegistered @event)
    {
        this.Registration = @event.Registration;
    }

    private void Handle(CarScrapped @event)
    {
        this.EndLifecycle();
    }
}

public class CarRegistered
{
    public string Registration { get; set; }
}

public class CarScrapped
{
    public string Registration { get; set; }
}
```