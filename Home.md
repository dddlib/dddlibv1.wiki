![dddlib](https://raw.githubusercontent.com/dddlib/dddlib/dev/assets/dddlib_cropped.png)
### TL;DR
[[Quickstart]]  
[[Quickstart (Persistence)]]

### What is dddlib?
A domain driven design library for .NET designed to take the pain out of coding domain models. Support is provided for [[value objects]], [[entities]], [[aggregate roots]], and [[business exceptions]]. Any domain models created with this library that are written following the [[guidelines]] may be packaged and distributed without any persistence specific dependency. These domain models will support [further extensibility](./Concepts#domain-model-reuse) whilst maintaining [persistence ignorance](./Concepts#persistence-ignorance).

### What is dddlib.Persistence?
The persistence companion for **dddlib** which is designed to help take the pain out of persisting domain models. Support for [[in-memory persistence]] and [[SQL Server persistence]] is provided out of the box for both [conventional](Conventional Persistence) and [event sourcing](Event Sourcing Persistence) based implementations of the models.