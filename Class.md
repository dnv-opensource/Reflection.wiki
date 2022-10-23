Use Class in order to register a type.
Syntax:
```cpp
Class<TypeToBeRegistered, Public<BaseClasses...>, AllocatorType,StorageType,AutoReflectorType>
```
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
