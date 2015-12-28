
1. Install the **dddlib.Persistence** nuget package into your solution:
 - Open Package Manager Console
 - ```PM> Install-Package dddlib.Persistence```

2. Create your [[domain model|Quickstart]]. For best results follow the [[guidelines]].
    ```csharp  
    public class Car : dddlib.AggregateRoot
    {
    } 
    ```  

3. Create a bootstrapper. Again, for best results follow the [[guidelines]].
    ```csharp  
    internal class Bootstrapper : dddlib.AggregateRoot
    {
    } 
    ```  

4. Choose your persistence mechanism.

5. Persist an instance of your aggregate root:
    ```csharp  
    var car = new Car();
    var repository = new dddlib.EventStoreRepository();
    repository.Save(car);
    ```  