> Many objects have no conceptual identity. These objects describe some characteristic of a thing.  
> _Eric Evans, Domain-driven Design: Tackling Complexity in the Heart of Software_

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
var areEqual = registraqtion == otherRegistration;
```