### Data types in C

You are used to Java data types such as int, char, float, and double, and probably have ever heard about byte 
(can be between -127 and 128) and long (64 bits integer). In C, try to think about types in a different way: 
everything is an integer, that is
- char is an integer
- short is an integer (or short int)
- int is an integer
- long is an integer (or long int)
The difference being, they all have different sizes:
- char is 1 byte (8 bits)
- short is 2 bytes (16 bits)
- int is 4 bytes (32 bits) 
- long is 8 bytes (64 bits)

You may think of char as a character, sure and that's how you normally use them (e.g. an array of characters),
but a character is really just a number between 0 and 255 (i.e. ASCII).
Basically, any variable is just a bunch of 0s and 1s. If I give you a string of 0s and 1s, you can read it as
whatever you want it to be (double and float are a bit different though).

### printf conversions
The most basic way of treating a variable differently is to print them out on the screen, and this is done
using format specifier. For example if `char c = 100`, then
```
printf("%d\n",c) \\ will prints outs 100
```
and
```
printf("%c\n",c) \\ will print out d
```
Here are more format specifiers that are commonly used
```
d, i    - int; signed decimal notation
o       - octal
x, X    - hexadecimal
u       - unsigned
c       - a single character
s       - char*
f       - double 
e, E    - double (see K&R Appendix B1.2)
g, G    - double (see K&R Appendix B1.2)
```

### Double and float precision

Here is the code that I used:

```
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int main(int argc, char* argv[]){

  float f = 1.0/3.0;
  float t1 = 0.0;
  for(int i = 0; i < 3000; i++){
    t1 = t1 + f;
  }
  printf("f is %.20g\n",t1);

  double d = 1.0/3.0;
  double t2 = 0.0;
  for(int i = 0; i < 3000; i++){
    t2 = t2 + f;
  }
  printf("d is %.20g\n",t2);
}
```
### String array

Note that there is no such thing as a string in C. You can only have arrays of characters. If you want to output an 
array of characters, there is a format specifier for it (%s), but just note that it's not that smart. It will keep
on printing characters until it hit a null character ('\0'). Give the following code a try:
```
char arr1[8] = "COMP2100";
char arr2[8] = "COMP1010";
printf("%s\n",arr1);
printf("%s\n",arr2);
```
Depending on your compiler, one of the output will show both strings, and again, this is because the arrays are 
allocated contiguously and there's no null character in between. If you set the array size to be 9 instead of 8,
a null character will be automatically placed at the end of the string.

Arrays are also very simple in C. Basically arr1 and arr2 is just the address of the first element of the array. So, 
if you do something like arr1[10] = 'X' or arr2[10] = 'X', you will mess up the other array (again, I don't know which
array will be placed before which on your compiler).

### Determining length of string

There are several ways to do this. Personally, I like
```
int count = 0;
for(int i = 0; arr[i] != 0; i++){
  count++;
}
```
Note that 0 is actually the null character ('\0' if you write it using char notation). 
If you know the sizeof function, you can also use it on the char array (which actually give the size of the string, not the array).

### bit fields in C (from 2018)

Easy to understand reading for Q3(d):
https://www.geeksforgeeks.org/bit-fields-c/

### C structs alignment (from 2018)

Have a read of https://en.wikipedia.org/wiki/Data_structure_alignment for more information