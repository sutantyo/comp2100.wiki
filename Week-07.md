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

To represent the sign s, we only need one bit, so the rest of the bits can be used for the exponent 
and the significand.
For floats (4 bytes), the arrangement is [ 1 | 8 | 23 ] and for doubles (8 bytes)
it is [ 1 | 11 | 52 ]. 

Note that we can make one saving in the above example : since a non-integer binary number 
always starts with 1, instead of storing
1.01101, we can just store 01101. There is an added special case if the exponent is 0, which is
the _denormalised_ form, as opposed to _normalised_ form. See the following table:

![Floating point numbers](https://i.imgur.com/JcuGpqR.png)

#### Normalised form

Let us discuss normalised form first. In the case of floats, we have 8 bits to represent the exponent, 
corresponding to 0 to 255. Since we also want to have negative exponents, we want these bits to represent
-126 to 127 instead (note that 0b00000000 and 0b11111111 cannot be used). We do not use two's complement 
this time around to represent the negative values, so we should simply assign -126 to 0b00000001, i.e. 1.
To do this conversion, we use the _bias_, which is 2^{k-1}-1 (i.e. 2^{7} - 1 = 127 for floats, 2^{10} - 1
= 1023 for doubles).

We use the remaining 23 bits to store the fraction. As the example above showed, the significand M
is actually computed as 1 + f (where f is the fraction bits). For example, if the number is 1.00101, then 
we can just store 00101, because the leading 1 is implicitly there. 

#### Denormalised form

This form is used to represent 0.0 and -0.0 (all zeroes except for the first bit), and also to represent
numbers very close to 0. In denormalised form, the exponent value is always 1 - bias, so in the case of
floats, we are looking at number in the form M  * 2^{-126}. 

Note that this time M does not have implicit 1 in front, so M = f, i.e. 0001 means 0.001 and 1001 means 1.001.

### Example

From the textbook, here is an 8-bit floating-point format, with 4 exponent bits, 3 fraction bits, and bias 7.

![floating point number example](https://i.imgur.com/93IEg61.png)

### Round-to-even

We can round number to the nearest even number when the number is exactly halfway. For example, 1.25, should it be rounded to 1.3 or 1.2? In round-to-even, it's 1.2. On the other hand, 1.35 will be rounded to 1.4.
There are reasons for doing this (statistical averages, see the textbook).

In the case of floating point numbers, we want to round them such that the least significant bit equals zero. 
For example, 10.11100 is halfway between 10.11 and 11.00.

Other examples:
* 10.010 is halfway between 10.0 and 10.1, and it will be rounded to 10.0
* 10.011 is halfway between 10.01 and 10.10, so it will be rounded to 10.10
* 10.110 is halfway between 10.10 and 11.00, so it will be rounded to 11.00
* 11.001 is halfway between 11.00 and 11.01, so it will be rounded to 11.00

### Smallest positive integer
The smallest positive integer which cannot be represented is 1 followed by all zeroes, then 1. Play around with a float converter, e.g. https://www.h-schmidt.net/FloatConverter/IEEE754.html, then put it 16,777,215, then 16,777,216.