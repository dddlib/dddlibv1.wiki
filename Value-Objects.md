> Many objects hare fundamentally defined by their attributes, but rather by a thread of continuity and identity.  
> _Eric Evans, Domain-driven Design: Tackling Complexity in the Heart of Software_

In **dddlib**, the following features are supported:
* [[Value object equality]] enables the author to utilize the default value object equality functionality or, in situations where that is insufficient, define custom value object equality.

* [[Value object serialization]] enables the author to control the serialization of the value object for persistence. This is a fundamental part of [[persistence ignorance]] and is mandatory in the instance where a value object _is_ the natural key for an aggregate root.