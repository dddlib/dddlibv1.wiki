One of the driving factors behind the design of **dddlib** was to have a domain model that was entirely independent of the persistence layer. Any domain model created with this library that is written following the [[guidelines]] may be packaged and shipped in isolation. These models will automatically support domain model reuse and persistence ignorance.

#### Domain Model Reuse
On occasion (for whatever reason) it may be desirable to extend some part of an existing domain model. In this situation **dddlib** provides the original model author with the ability to customize all aspects of the model that are required to facilitate reuse. Ultimately, the model author will be creating a class library containing classes that may be inherited. However, there are additional concerns beyond those that would ordinarily have to be considered for inheritance - specifically relating to persistence. These are covered in the section below.

#### Persistence Ignorance
Model authors should not have to consider the implementation specific concerns of the persistence layer. However, there are some persistence concerns are inherently specific to the model.  

For example, in many repository implementations equality operations for identity comparison are performed in the persistence layer. This makes no sense in the context of a domain model where the natural key of an aggregate may be a [[value object|value objects]] implemented using a [custom equality comparer](../Value-Object-Equality#custom-value-object-equality). In **dddlib** all equality operations including identity comparison are persistence independent.

The topics below detail how to customize the model for reuse:
* [[Aggregate Root Reconstitution]]
* [[Aggregate Root Mementos]]
* [[Value Object Serialization]]