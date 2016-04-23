In **dddlib** it is possible to model change in state as events. This can make your model cleaner by separating the business logic (whether something _can_ happen) from the change itself (when something _has_ happened). In addition, this approach opens up the possibility to persist using an event store.

Below is a conventional aggregate root modelling a (trivial) vehicle:
```csharp
public class Vehicle : dddlib.AggregateRoot
{
    public Vehicle(string registration)
    {
        // business logic
        if (string.IsNullOrEmpty(registration) ||
            !registration.StartsWith("J", System.StringComparison.OrdinalIgnoreCase))
        {
            throw new dddlib.BusinessException(
                string.Format(
                    "The specified registration '{0}' must start with a 'J'.", 
                    registration));
        }

        // change in state
        this.Registration = registration;
    }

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
            !registration.StartsWith("J", System.StringComparison.OrdinalIgnoreCase))
        {
            throw new dddlib.BusinessException(
                string.Format(
                    "The specified registration '{0}' must start with a 'J'.", 
                    registration));
        }

        this.Apply(new CarRegistered { Registration = registration});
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
In this example, the re-written model separates the business logic from the change in state. After the business logic has been validated a call is made to ```Apply``` with an event that describes the change in state. Internally, a call is made to the private ```Handle``` method where the change in state is applied to the aggregate.