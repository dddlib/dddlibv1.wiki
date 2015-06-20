> Many objects have no conceptual identity. These objects describe some characteristic of a thing.  
> _Eric Evans, Domain-driven Design: Tackling Complexity in the Heart of Software_

In **dddlib**, value object equality is determined by the values of the public properties of a value object. If custom value object equality is required then this can be specified in the [[bootstrapper]] for the assembly.

Below is a value object modelling a (trivial) vehicle registration:
```csharp
public class Registration : dddlib.ValueObject<Registration>
{
    public Registration(string number)
    {
        // business logic goes here...
        this.Number = number;
    }
 
    public string Number { get; private set; }
}
```
Instances of this registration exhibit value equality:
```csharp
var registration = new Registration("W807ASB");
var otherRegistration = new Registration("W807ASB");

// these are equal
var areEqual = registration == otherRegistration;
```
### Custom Value Object Equality
If a value object requires custom value equality it is possible to specify an equality comparer in the [[bootstrapper]].  
For example, to make the registration case-insensitive:
```csharp
internal class Bootstrapper : dddlib.Configuration.IBootstrapper
{
    public void Bootstrap(IConfiguration configure)
    {
        configure.ValueObject<Registration>()
            .ToUseEqualityComparer(new RegistrationEqualityComparer());
    }
}

internal class RegistrationEqualityComparer : System.Collections.Generic.IEqualityComparer<Registration>
{
    public bool Equals(Registration x, Registration y)
    {
        return string.Equals(x.Number, y.Number, StringComparison.OrdinalIgnoreCase);
    }

    public int GetHashCode(Registration obj)
    {
        return obj.GetHashCode();
    }
}
```
Instances of this registration now exhibit case-insensitive value equality:
```csharp
var registration = new Registration("W807ASB");
var otherRegistration = new Registration("w807asb"); // different case

// these are equal
var areEqual = registration == otherRegistration;
```