
1. Install the **dddlib.Persistence** nuget package into your solution:
 - Open Package Manager Console
 - ```PM> Install-Package dddlib.Persistence```

2. Create your [[domain model|Quickstart]]. For best results follow the [[guidelines]].

3. Choose your persistence mechanism.  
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
            this.Registration = registration;
        }

        [dddlib.NaturalKey]
        public string Registration { get; private set; }

        protected override object GetState()
        {
            return new Memento { Registration = this.Registration };
        }

        protected override void SetState(object memento)
        {
            var car = (Memento)memento;
            this.Registration = car.Registration;
        }

        // an object used to describe the state of the aggregate root
        private class Memento
        {
            public string Registration { get; set; }
        }
    }
    ```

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

        private void Handle(CarRegistered @event)
        {
            this.Registration = @event.Registration;
        }
    }

    public class CarRegistered
    {
        public string Registration { get; set; }
    }
    ```

4. Persist an instance of your aggregate root:
    ```csharp  
    var car = new Car("W807ASB");
    var repository = new dddlib.Persistence.Memory.MemoryRepository<Car>();
    repository.Save(car);
    ```  