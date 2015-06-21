In **dddlib** when the business logic criteria are not met then a business exception should be thrown.

> The model author should take care to ensure that there is sufficient information in the content of the exception message that a business user of the system would understand it.

Below is a value object modelling a (trivial) vehicle registration for Jersey (CI) where all vehicle registrations begin with a 'J':
```csharp
public class Registration : dddlib.ValueObject<Registration>
{
    public Registration(string number)
    {
        // business logic...
        if (string.IsNullOrEmpty(number) ||
            !number.StartsWith("J", System.StringComparison.OrdinalIgnoreCase))
        {
            throw new dddlib.BusinessException(
                string.Format(
                    "The specified registration '{0}' does not start with a 'J'.", 
                    number));
        }

        this.Number = number;
    }

    public string Number { get; private set; }
}
```

It is not possible to instantiate an instance of this registration unless it starts with the letter 'J':
```csharp
// this will throw a BusinessException
var registration = new Registration("W807ASB");
```