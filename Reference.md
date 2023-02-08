# Reference/Coments

is an array. You can refer to anything referenced by a reference or a list. Prefixing the referenced type name with / makes it read-only.

`^int a.new(10); // create an array of 10 ints
a = a[1..9]; // slice from 2nd to 9th
a.new(0); // create a new array for 0
          // However, an array of length 0 does not have a mutex
ref c = a; // Dynamic type reference. A reference type that points to a reference type cannot be assigned
int id = c.typeid; // same value as typeidof(int)
index size = c.typesize; // same value as sizeof(int)
c.cast(a=); // Cast to static type. cannot operate on dynamic type
            // return false if the cast failed`