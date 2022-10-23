Use Class in order to register a type.
Syntax:
```cpp
Class<TypeToBeRegistered, Public<BaseClasses...>, AllocatorType,StorageType,AutoReflectorType>
```
* **TypeToBeRegistered** is mandatory.
* **Public<BaseClasses...>** _(optional)_ lists the direct baseclasses of this type. 
  * Defaults to Public<>
* **AllocatorType** _(optional)_ specifies the allocator used when defining constructors. Defaults to
  * Defaults to std::allocator<TypeToBeRegistered>
* **StorageType** _(optional)_ Can be either a value such as TypeToBeRegistered, or a smart pointer such as std::shared_ptr<TypeToBeRegistered>
  * Defaults to TypeToBeRegistered*
* **AutoReflectorType** _(optional)_ Specifies whether base classes should automatically be registered when registering this class.
  * Defaults to AutoReflector. which enforces base classes to be automatically registered, and give compile time error if DoReflect for that type is not found.
Only the first argument is mandatory. The order of the other optional arguments is not important.
# Examples:
## Trivial case
```cpp
//Class is defined like this:
//class Point {};
Class<Point> cls(typeLibrary,"Point");
```
The type Point is registered with the type system with the name "Point".
## Adding inheritance information
```cpp
//Class is defined like this:
//class Point : public Shape {};
Class<Point, Public<Shape>> cls(typeLibrary,"Point");
```
