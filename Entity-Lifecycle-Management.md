In **dddlib**, responsibility for managing entity lifecycle lies with the model author. However, there is the ability to use some of the base class functionality to record the end of an entity's lifecycle.

Below is an example of a car model which makes use of the underlying entity lifecycle functionality. By calling ```this.EndLifecycle();``` the value of ```this.IsDestroyed``` is set to ```true```. This can then be explicitly used in other methods.

```csharp
public class Car : dddlib.Entity
{
    public Car(string registration)
    {
        // business logic goes here...
        this.Registration = registration;
    }

    [dddlib.NaturalKey]
    public string Registration { get; private set; }

    public void DriveSomewhere()
    {
        // the author of the model is responsible for this logic...
        if (this.IsDestroyed)
        {
            throw new dddlib.BusinessException(
                "Cannot drive a car that has been scrapped!");
        }

        // drive somewhere...
    }

    public void Scrap()
    {
        this.EndLifecycle();
    }
}
```