> It is important to note that there is no _Quickstart_ to modelling a domain as every model will be specific within the bounded context of the domain being modelled. However, you can find the basics below for using **dddlib** to write the model for your domain.

1. Install the **dddlib** nuget package into your solution:
 - Open Package Manager Console
 - ```PM> Install-Package dddlib```

2. Create your domain model. For best results follow the [[guidelines]].
 - Create an [[aggregate root|aggregate roots]] by creating a class that inherits from ```AggregateRoot```:  
   ```public class SomeThing : dddlib.AggregateRoot { }```  

 - Create an [[entity|entities]] by creating a class that inherits from ```Entity```:  
   ```public class SomeOtherThing : dddlib.Entity { }```  

 - Create a [[value object|value objects]] by creating a class that inherits from ```ValueObject<T>```:  
   ```public sealed class SomeValue : dddlib.ValueObject<SomeValue> { }```  

3. Configure your domain model by creating a [[bootstrapper]] class that implements from ```IBootstrapper```:  

    ```csharp  
    internal class Bootstrapper : dddlib.Configuration.IBootstrapper
    {
        public void Bootstrap(dddlib.Configuration.IConfiguration configure)
        {
            // configuration goes here...
        }
    } 
    ```  
Again, for best results follow the [[guidelines]].

Below are some examples of domain models written using **dddlib**:
- ScheduleR