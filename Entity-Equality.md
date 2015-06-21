In **dddlib** entity equality is determined by the value of the natural key of the entity. The natural key for an entity can be specified in the metadata of the entity class or in the [[bootstrapper]] for the assembly.

Below is an entity modelling a (trivial) vehicle:
```csharp
public class Vehicle : dddlib.Entity
{
    public Vehicle(string registration)
    {
        this.Registration = registration;
    }

    // decorate the natural key property with the NaturalKey attribute
    [dddlib.NaturalKey]
    public string Registration { get; private set; }
}
```
Instances of this vehicle exhibit value equality:
```csharp
var vehicle = new Vehicle("W807ASB");
var otherVehicle = new Vehicle("W807ASB");

// these are equal
var areEqual = vehicle == otherVehicle;
```
It is also possible to specify the natural key of an entity in the [[bootstrapper]]. In this instance it is not necessary to decorate the natural key property of the entity with the ```NaturalKey``` attribute.
```csharp
internal class Bootstrapper : dddlib.Configuration.IBootstrapper
{
    public void Bootstrap(dddlib.Configuration.IConfiguration configure)
    {
        configure.Entity<Vehicle>()
            .ToUseNaturalKey(vehicle => vehicle.Registration);
    }
}
```
