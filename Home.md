![dddlib](https://raw.githubusercontent.com/dddlib/dddlib/dev/assets/dddlib_large.png)
### What is dddlib?
A domain driven design library for .NET. It is designed to take the pain out coding domain models. Support is provided for value objects, entities, aggregate roots, and business exceptions. Any models created with this library that are written following the guidelines may be packaged, deployed, and shipped in isolation. These models will automatically support domain model reuse and persistence independence.

The basic features are:
* Aggregate root equality
* Entity equality
* Entity lifecycle management
* Value object equality
* Business exceptions

The event sourcing features are:
* Aggregate root event application
* Aggregate root entity mapping
* Aggregate root value object mapping
* Aggregate root lifecycle management

The persistence features are:
* Aggregate root mementos
* Value object serialization