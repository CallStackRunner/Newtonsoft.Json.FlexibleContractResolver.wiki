For the current moment this library is not recommended to use in production, it has a very little amount of functionality (just enough for write [introduction](https://github.com/CallStackRunner/Newtonsoft.Json.FlexibleContractResolver/wiki/Introduction) and readme), probably some amount of bugs (unit tests written only for very basic cases) and uncertain vision of final API (breaking changes expected).

However a large amount of functionality is planned, bugs will be found and fixed, code coverage will be high eventually.

Attempt to describe future of this library performed in following roadmap:
* Basic model, type members JSON bindings mapping, ignoring (**0.1.0**)
* Fluent builders for serialization configuration (**0.2.0**)

`<<WE ARE HERE>>`

* Configurable retrieving for type members values, conditional type members ignoring (**0.3.0**)
* A way to organize serialization configurations for different classes, more handy ways to pass resolver in [de]serialization methods (**0.4.0**)
* Raising the code coverage to 100% (or near), publication to nuget gallery, happiness (**1.0.0**)

`<<minimal supposed moment of stability>>`

* Bugs fixing, future ideas (some of them are there now but requires investigation), approaching to support of the same set of configurable features as Newtonsoft.Json provides