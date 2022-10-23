The purpose of the Reflection library is to expose information about your data structures at runtime.
* The information is made available in the [ITypeLibrary](ITypeLibrary).
* The information about one specific class is stored in [IType](IType).
* Registering a class or struct is done using [Class](Class)
* Registering an enum or enum class is done using [Enum](Enum)
* Add a method for each of the types you want to add reflection for: [DoReflect](DoReflect)
* Call the DoReflect method indirectly using the method [Reflect](Reflect)
