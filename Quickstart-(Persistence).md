
1. Install the **dddlib.Persistence** nuget package into your solution:
 - Open Package Manager Console
 - ```PM> Install-Package dddlib.Persistence```

2. Create your domain model. For best results follow the [[guidelines]].  
   _The code below is provided as an example only._

   ```csharp  
    public class Car : dddlib.AggregateRoot
    {
        // used for reconstitution only
        protected internal Car()
        {
        }

        public Car(string registration)
        {
            // business logic goes here...
            this.Apply(new CarRegistered { Registration = registration });
        }

        [dddlib.NaturalKey]
        public string Registration { get; private set; }

        // used for conventional reconstitution or snapshot loading
        protected override object GetState()
        {
            return new Memento { Registration = this.Registration };
        }

        // used for conventional persistence or snapshot saving
        protected override void SetState(object memento)
        {
            var car = (Memento)memento;
            this.Registration = car.Registration;
        }

        private void Handle(CarRegistered @event)
        {
            this.Registration = @event.Registration;
        }

        // an object used to describe the state of the aggregate root
        private class Memento
        {
            public string Registration { get; set; }
        }
    }

    public class CarRegistered
    {
        public string Registration { get; set; }
    }
    ```

3. Choose your persistence mechanism and persist (and reconstitute) an instance of your [[aggregate root|aggregate roots]].  

   - To use conventional persistence:

     ```csharp  
     // optionally, use SQL Server: new dddlib.Persistence.SqlServer.SqlServerRepository<Car>();
     var repository = new dddlib.Persistence.Memory.MemoryRepository<Car>();

     var car = new Car("W807ASB");
     repository.Save(car);

     var sameCar = repository.Load(car.Registration);
     ```  

   - To use event based persistence:

     ```csharp  
     // optionally, use SQL Server: new dddlib.Persistence.SqlServer.SqlServerEventStoreRepository();
     var repository = new dddlib.Persistence.Memory.MemoryEventStoreRepository();

     var car = new Car("W807ASB");
     repository.Save(car);

     var sameCar = repository.Load<Car>(car.Registration);
     ```  