 - To create an [[aggregate root|aggregate roots]], create a class that inherits from ```AggregateRoot```:  
   ```csharp
public class MyAggregateRoot : dddlib.AggregateRoot
{
}
```  

 - To create an [[entity|entities]], create a class that inherits from ```Entity```:  
   ```csharp
public class SomeOtherThing : dddlib.Entity
{
}
```  

 - To create a [[value object|value objects]], create a class that inherits from ```ValueObject<T>```:  
   ```csharp
public sealed class SomeValue : dddlib.ValueObject<SomeValue>
{
}
```  

The linked topics below detail how to customize the model for reuse:
* [[Aggregate Root Reconstitution]]
* [[Aggregate Root Mementos]]
* [[Value Object Serialization]]