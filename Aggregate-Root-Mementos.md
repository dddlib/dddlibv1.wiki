In **dddlib** the current state of an aggregate root may be persisted through using a repository. Whilst the act of persisting the state is external to the aggregate root, the representation of the state and its contents are the responsibility of the aggregate root. It is always necessary to define these representations when using a [conventional](Conventional Persistence) repository for persistence and optionally required when using an [event sourcing](Event Sourcing Persistence) based repository; depending on whether aggregate root [[snapshotting]] is desired.

The current state of an aggregate root may be described using a memento. In the example below the methods ```GetState``` and ```SetState``` have been overridden. In addition, a private class named ```Memento``` has been declared to represent the state.

```csharp
public class Car : dddlib.AggregateRoot
{
    // used for reconstitution only
    protected internal Car()
    {
    }

    public Car(string registration)
    {
        // business logic goes here...
        this.Registration = registration;
    }

    [dddlib.NaturalKey]
    public string Registration { get; private set; }

    // used for conventional reconstitution or snapshot loading
    protected override object GetState()
    {
        return new Memento { Registration = this.Registration };
    }

    // used for conventional persistence or snapshot saving
    protected override void SetState(object memento)
    {
        var car = (Memento)memento;
        this.Registration = car.Registration;
    }

    // an object used to describe the state of the aggregate root
    private class Memento
    {
        public string Registration { get; set; }
    }
}
```