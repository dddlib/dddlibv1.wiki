![dddlib](https://raw.githubusercontent.com/dddlib/dddlib/dev/assets/dddlib_large.png)
### What is dddlib?
A domain driven design library for .NET. It is designed to take the pain out of coding domain models. Support is provided for value objects, entities, aggregate roots, and business exceptions. Any models created with this library that are written following the guidelines may be packaged, deployed, and shipped in isolation. These models will automatically support domain model reuse and persistence independence.

The basic features are:
* Value object equality
* Entity equality
* Aggregate root equality
* Entity lifecycle management
* Business exceptions

The event sourcing features are:
* Aggregate root event application
* Aggregate root entity mapping
* Aggregate root value object mapping
* Aggregate root lifecycle management

The persistence features are:
* Aggregate root mementos
* Value object serialization

### What is dddlib.Persistence?
The persistence companion for dddlib. It is designed to help take the pain out persisting domain models. Both in-memory and SQL Server support is provided for both memento and event sourcing persistence.

The in-memory persistence features are:
* Memory memento persistence
* Memory event persistence

The SQL Server persistence features are:
* SQL Server memento persistence
* SQL Server event persistence