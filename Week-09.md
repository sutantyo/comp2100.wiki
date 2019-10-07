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
```
sete = setz (D <- ZF)
sets        (D <- SF)
setl        (D <- SF ^ OF)
setb        (D <- CF)
```
These set instructions are based on FLAGS register, which are a 1-bit flags that was triggered by some instruction. 
As far as I know, these are the ones that you are going to need (there are more):
```
ZF - zero flag, if result was 0
SF - sign flag, if result was negative
OF - overflow flag, if an overflow occurred during an add or sub
CF - carry flag, 
```

#### CF vs OF

CF is set when you add/sub two unsigned numbers and there is an overflow. OF is set when you use signed numbers
instead of unsigned.


compare1:
    cmpl    %esi, %edi
    setl    %al
    movzbl  %al, %eax
    ret