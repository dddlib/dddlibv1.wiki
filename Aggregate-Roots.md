> Aggregates mark off the scope within which invariants have to be maintained at every stage of the lifecycle.  
> _Eric Evans, Domain-driven Design: Tackling Complexity in the Heart of Software_

In **dddlib** the following features are supported:
* [[Aggregate root equality]] enables the author to specify the natural key of an entity which is then used for equality operations.

* [[Aggregate root lifecycle management]] enables the author to control the behaviour of an entity based on providing information on whether it's lifecycle has ended or not.

* [[Aggregate root event application]] enables the author to design the model using an event based approach which in turn opens up the possibility of using [event based persistence](./Concepts#event-based-persistence).

* [[Aggregate root value object mapping]] provides the ability to pre-define value object to event mappings for use inside the aggregate root.

* [[Aggregate root entity mapping]] provides the ability to pre-define entity to event mappings for use inside the aggregate root.

* [[Aggregate root reconstitution]] enables the author to specify the uninitialized factory used for reconstitution of the aggregate root.

* [[Aggregate root mementos]] enables the author to control the representation of the aggregate root that is passed to the persistence layer.