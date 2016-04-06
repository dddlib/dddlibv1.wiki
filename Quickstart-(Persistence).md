
1. Install the **dddlib.Persistence** nuget package into your solution:
 - Open Package Manager Console
 - ```PM> Install-Package dddlib.Persistence```

2. Create your [[domain model|Quickstart]]. For best results follow the [[guidelines]].

3. Choose your persistence mechanism.

4. Persist an instance of your aggregate root:
    ```csharp  
    var car = new Car("W807 ASB");
    var repository = new dddlib.EventStoreRepository();
    repository.Save(car);
    ```  