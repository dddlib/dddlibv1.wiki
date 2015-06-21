In **dddlib** it is not always possible to specify all the features that you want to take advantage of in the model itself. In this case you can create a bootstrapper by implementing the ```dddlib.Configuration.IBootstrapper``` interface. Only one instance of a bootstrapper is allowed per-assembly. It is recommended that the bootstrapper is declared with internal scope.

Below is an example of a bootstrapper:
```csharp
internal class Bootstrapper : dddlib.Configuration.IBootstrapper
{
    public void Bootstrap(dddlib.Configuration.IConfiguration configure)
    {
        configure.AggregateRoot<Car>()
            .ToReconstituteUsing(() => new Car())
            .ToUseNaturalKey(car => car.Registration);

        configure.ValueObject<Registration>()
            .ToUseEqualityComparer(new RegistrationEqualityComparer())
            .ToUseValueObjectSerializer(new RegistrationSerializer())
            .ToMapToEvent<CarRegistered>(
                (reg, @event) => @event.Registration = reg.Number });
    }
}
```
You can use the bootstrapper to configure all **dddlib** features for any part of your model.