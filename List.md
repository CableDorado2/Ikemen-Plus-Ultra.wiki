# List

An array that can be appended. You can refer to anything referenced in the list.

`%int a.new(10); // create an array of 10 ints that can be appended
a.new[10] = 0; // set length to 11 and assign 0 to 11th
a.new[-1] = 0; // increment the length by 1 and assign 0 to the last element
a.new[-2] = 0; // Increase the length by 2 and assign 0 to the penultimate element
a .= 0; // append 0
a .= a[0..2]; // append the first and second elements
%int b = a; // refers to the same thing as a
            // However, assigning a list of length 0 has the same meaning as b.new(0)
list c = a; // dynamic type list. Usage is the same as dynamic type reference`