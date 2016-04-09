> It is important to note that there is no "quick start" to modelling a domain as every model will be specific to the bounded context within which the domain is being modelled. However, you can find the basics principals below for using **dddlib** to write a model for your domain.

1. Install the **dddlib** nuget package into your solution:
 - Open Package Manager Console
 - ```PM> Install-Package dddlib```

2. Create your domain model. For best results follow the [[guidelines]].  
   _The code below is provided as an example only and does not satisfy the requirements for persistence. For an example that does please refer to the [[persistence quick start|Quickstart (Persistence)]]._

   ```csharp  
   public class Car : dddlib.AggregateRoot
   {
       public Car(string registration)
       {
           // business logic goes here...
           this.Registration = registration;
       }

       [dddlib.NaturalKey]
       public string Registration { get; private set; }
   } 
    ```

3. Optionally, configure your domain model by creating a [[bootstrapper]] class that implements from ```IBootstrapper```. Again, for best results follow the [[guidelines]].  
   _The code below is provided as an example only._

   ```csharp  
   internal class Bootstrapper : dddlib.Configuration.IBootstrapper
   {
       public void Bootstrap(dddlib.Configuration.IConfiguration configure)
       {
           // configuration goes here...
           configure.AggregateRoot<Car>().ToUseNaturalKey(car => car.Registration);
       }
   } 
    ```  

4. Use your domain model.  
   _The code below is provided as an example only._

   ```csharp  
   var car = new Car("W807 ASB");
   var sameCar = new Car("W807 ASB");

   // trivial example of usage...
   var areEqual = car == sameCar;
    ```

5. Optionally, [[persist|Quickstart (Persistence)]] your [[aggregate roots]] once they have been created.   

Below are some examples of domain models written using **dddlib**:
- ScheduleR