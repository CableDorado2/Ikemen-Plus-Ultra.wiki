# Definition

A definition of a return type, a function name, and an argument list is considered a function definition. Only basic data types, enumeration types, reference types, function pointers, and member function pointers can be returned. Putting a / before the definition makes it a public function that prohibits assignment to member variables.

`int f(int x)`

`{`

`  ret x;`

`}`

.. can be written after the return type.

`..f(int x) int`

`{`

`  ret x;`

`}`

Function definitions can also be written using [Signature Types](https://github.com/CableDorado2/Ikemen-Plus-Ultra/wiki/Signature-Type)

`$int(int) f(x)`

`{`

`  ret x;`

`}`