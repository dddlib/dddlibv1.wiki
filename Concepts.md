One of the driving factors behind the design of **dddlib** was to have a domain model that was entirely independent of the persistence layer. Any domain model created with this library that is written following the [[guidelines]] may be packaged and shipped in isolation. These models will automatically support domain model reuse and persistence ignorance.

#### Domain Model Reuse
On occasion (for whatever reason) it may be desirable to extend some part of an existing domain model. In this situation **dddlib** provides the original model author with the ability to customize all aspects of the model that are required to facilitate reuse. You may consider this the same as developing a model which contains classes that may be inherited.

#### Persistence Ignorance
Model authors should not have to consider the implementation specific concerns of the persistence layer. However, there are some persistence concerns are inherently specific to the model.  

For example, in many repository implementations equality operations for identity comparison are performed in the persistence layer. This makes no sense in the context of a domain model where the natural key of an aggregate may be a [[value object|value objects]] implemented using a [custom equality comparer](../Value-Object-Equality#custom-value-object-equality). In **dddlib** all equality operations including identity comparison are persistence independent.

#### Event Based Persistence
Unlike conventional persistence where the current state of an aggregate root is stored, event based persistence stores the events that have occurred as a result of operations on an aggregate root. Providing that the model being persisted implements [[aggregate root event application]] then event based persistence can be used.