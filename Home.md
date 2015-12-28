![dddlib](https://raw.githubusercontent.com/dddlib/dddlib/dev/assets/dddlib_cropped.png)
### TL;DR
[[Quickstart]]  
[[Quickstart (Persistence)]]

### What is dddlib?
A domain driven design library for .NET designed to take the pain out of coding domain models. Support is provided for [[value objects]], [[entities]], [[aggregate roots]], and [[business exceptions]]. Any models created with this library that are written following the [[guidelines]] may be packaged, and shipped in isolation. These models will automatically support [domain model reuse](./Concepts#domain-model-reuse) and [persistence ignorance](./Concepts#persistence-ignorance).

### What is dddlib.Persistence?
The persistence companion for **dddlib** which is designed to help take the pain out persisting domain models. Support for [[in-memory persistence]] and [[SQL Server persistence]] is provided for both memento and event sourcing based implementations of the models.