In **dddlib** value objects are serialized when they are the natural key of an aggregate root that is being persisted. Default serialization converts the values of the public properties of a value object into a JSON representation. If custom value object serialization is required then this can be specified in the [[bootstrapper]] for the assembly.

> The serialized representation is _never_ used for equality operations.

In order to use the default serialization functionality, the value object must have:
* public properties for all of the characteristics that represent it's value
* a constructor which contains arguments for each of these properties

Below is an example of a value object and it's corresponding instantiation:
```csharp
public class Registration : dddlib.ValueObject<Registration>
{
    public Registration(string number)
    {
        this.Number = number;
    }
 
    public string Number { get; private set; }
}
```
```csharp
var registration = new Registration("W807ASB");
```
The serialized representation of that registration would look like this:
```json
{"Number":"W807ASB"}
```
#### Custom Value Object Serialization
If a value object requires custom serialization it is possible to specify a serializer in the [[bootstrapper]]. You can do this in 2 ways. The examples below demonstrate how to make the registration serialize to a string.

* Either, implement ```dddlib.Runtime.IValueObjectSerializer``` interface:  
  ```csharp
  internal class Bootstrapper : dddlib.Configuration.IBootstrapper
  {
      public void Bootstrap(dddlib.Configuration.IConfiguration configure)
      {
          configure.ValueObject<Registration>()
              .ToUseValueObjectSerializer(new RegistrationSerializer());
      }
  }
  
  internal class RegistrationSerializer : dddlib.Runtime.IValueObjectSerializer
  {
      public string Serialize(object valueObject)
      {
          var registration = (Registration)valueObject;
          return registration.Number;
      }
  
      public object Deserialize(string serializedValueObject)
      {
          var registrationNumber = serializedValueObject;
          return new Registration(registrationNumber);
      }
  }
  ```

* or, provide serialization delegates:  
  ```csharp
  internal class Bootstrapper : dddlib.Configuration.IBootstrapper
  {
      public void Bootstrap(dddlib.Configuration.IConfiguration configure)
      {
          configure.ValueObject<Registration>()
              .ToUseValueObjectSerializer(
                  registration => registration.Number, 
                  number => new Registration(number));
      }
  }
  ```  

In both these cases the serialized instance of that registration would now look like this:
```json
"W807ASB"
```