In **dddlib** it is possible to model change in state as events. This can make your model cleaner by separating the business logic (whether something _can_ happen) from the change itself (when something _has_ happened). In addition, this approach opens up the possibility to persist using an event store.

Below is a conventional aggregate root modelling a (trivial) vehicle:
```csharp
public class Vehicle : dddlib.AggregateRoot
{
    public Vehicle(string registration)
    {
        // business logic
        if (string.IsNullOrEmpty(registration) ||
            !number.StartsWith("J", System.StringComparison.OrdinalIgnoreCase))
        {
            throw new dddlib.BusinessException(
                string.Format(
                    "The specified registration '{0}' must start with a 'J'.", 
                    number));
        }

        // change in state
        this.Registration = registration;
    }

    // decorate the natural key property with the NaturalKey attribute
    [dddlib.NaturalKey]
    public string Registration { get; private set; }
}
```
This model can be re-written to make use of the event application functionality:
```csharp
public class Car : dddlib.AggregateRoot
{
    public Car(string registration)
    {
        // business logic
        if (string.IsNullOrEmpty(registration) ||
            !number.StartsWith("J", System.StringComparison.OrdinalIgnoreCase))
        {
            throw new dddlib.BusinessException(
                string.Format(
                    "The specified registration '{0}' must start with a 'J'.", 
                    number));
        }

        this.Apply(new CarRegistered { Registration = registration });
    }

    [dddlib.NaturalKey]
    public string Registration { get; private set; }

    private void Handle(CarRegistered @event)
    {
        // change in state
        this.Registration = @event.Registration;
    }
}

public class CarRegistered
{
    public string Registration { get; set; }
}
```