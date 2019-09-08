Note that the questions for this week are taken from the textbook and you can find the solutions there.

### Floating point numbers

To understand floating point representation in C, just think about a number in scientific notation
```
   3.14159 * 10^12
```
except that since we are in base 2, so we can have something like
```
 1.01101 * 2^52
```
where 1.011101 is a fractional binary number: the bits after the decimal point represents negative 
powers, so 0.1 = 2^{-1} = 1/2 (in decimal), 0.01 = 2^{-2} = 1/4, 0.11 = 3/4.

The IEEE floating-point-standard represents a number in the form
```
  V = (-1)^s * M * 2^E
```
where 
* the _sign_ s determines if the number is negative or positive (0 is a special case)
* the _exponent_ E is the exponent
* the _significand_ M is a fractional binary number

Note that we can make one saving: since a non-integer binary number always starts with 1, instead of storing
1.01101, we can just store 01101. There is an added special case if the exponent is 0, which is
the _denormalised_ form (see below).



To represent the sign s, we only need one bit, so the rest of the bits can be used for the exponent 
and the significand.
For floats (4 bytes), the arrangement is [ 1 | 8 | 23 ] and for doubles (8 bytes)
it is [ 1 | 11 | 52 ]. 



### Categories of single-precision floating-point values
![Floating point numbers](https://i.imgur.com/JcuGpqR.png)


![floating point number example](https://i.imgur.com/93IEg61.png)