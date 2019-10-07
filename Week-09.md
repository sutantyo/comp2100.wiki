### Question 1

The questions asks you to determine the data type of the parameters a and b, that is, how many bytes are they, and if
they are signed or unsigned

Please refer to your assembly reference, but at any case, here are the important ones:
```
%al   -> %ax   -> %eax  -> %rax  (return value)
%sil  -> %si   -> %esi  -> %rsi  (2nd argument)
%dil  -> %di   -> %edi  -> %rdi  (1st argument)
```
and the set instructions:
![Set Instructions](https://i.imgur.com/Wp9W7ec.png)
These set instructions are based on the *condition codes*, which are special 1-bit registers
that changes depending on the most recent operation.
As far as I know, these are the ones that you are going to need (there are more):
```
Condition codes:

ZF - zero flag      set to 0 if result is non-zero, set to 1 if result is zero
SF - sign flag      set to 0 if result is non-negative, set to 1 if result is negative
OF - overflow flag  set to 1 if there was a carry in signed add/sub
CF - carry flag     set to 1 if there was a carry in unsigned add/sub
```
For example, suppose we are doing t = a + b, then these are the conditions that will set the flags:
```
CF   (unsigned) t < (unsigned) a 
ZF   (t == 0)
SF   (t < 0)
OF   (a < 0 == b < 0) && (t < 0 != a < 0)
```

CF is set when you add/sub two unsigned numbers and there is an overflow. OF is set when you use signed numbers
instead of unsigned. Note however that CF and SF are both set regardless if the operation was on unsigned
or signed (see Q3c).


### Question 3

See notes on flags above. Some important notes:
* (b) will set CF to 1 because the unsigned subtraction overflows 
(inputs are two small unsigned numbers, but output is a big unsigned number)
* (c) `cmpl` is the same as `subl`, in a sense that they both subtract, but `cmpl` does not store the result
### Question 4

You may need these to work out the jumps
![jumps](https://i.imgur.com/7yrECrQ.png)