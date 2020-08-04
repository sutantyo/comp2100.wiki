### Data types in C

You are used to Java data types such as int, char, float, and double, and probably have ever heard about byte 
(can be between -127 and 128) and long (64 bits integer). In C, try to thing about type in a different way: 
everything is an integer, and the different types we have just tells use how many bits we use to represent
that number (the story is a bit different with float and double).

Basically, any variable is just a bunch of 0s and 1s. If I give you a string of 0s and 1s, you can read it as
whatever size integer you want.

### printf conversions

```
d, i    - int; signed decimal notation
o       - octal
x, X    - hexadecimal
u       - unsigned
c       - a single character
s       - char*
e, E    - double (see K&R Appendix B1.2)
g, G    - double (see K&R Appendix B1.2)
```
### bit fields in C

Easy to understand reading for Q3(d):
https://www.geeksforgeeks.org/bit-fields-c/

### C structs alignment

Have a read of https://en.wikipedia.org/wiki/Data_structure_alignment for more information