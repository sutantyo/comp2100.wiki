### Code Example

Here is the code that I am using for the example this week.

```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>

int f2(long a, int b, int* p){

  int x = ((int) a) + b + p[0];
  return x + 5;
}

int f1(long* p1, int* p2, char* p3){

  p1[2] = 19;
  p2[3] = 20;
  p3[1] = 'd';

  int x = f2(p1[0],p2[1],p2);
  return x + 10;
}

int main(int argc, char* argv[]){

  long a[4] = {1,2,3,4};
  int b[4] = {5,6,7,8};
  char c[4] = {10,11,12,13};

  int x = f1(a,b,c);

  int d = x + 10;
}
```
To compile, I use the flags `-O0 -g` (optimisation level 0, i.e. don't optimise, which should be the default, but well, just to be safe).


### Inspecting variables, registers, memory

Reference: https://visualgdb.com/gdbreference/commands/x 

One thing you can do in gdb (which probably isn't that useful for the assignment) 
is that you can print the value of a variable declared within the scope. 
For example, if you are in the scope of main, you can print out the values of each variable, and also get their type and size.
By the way, the values, don't expect to see the same numbers everywhere, because some values are random (e.g. memory addresses),
so they will change every time you compile the code.
```
>>> print a // why do you get weird values here?
$7 = {[0] = 140737351932400, [1] = 0, [2] = 93824992233392, [3] = 93824992232800}   
>>> print &a
$8 = (long (*)[4]) 0x7fffffffe9c0
>>> ptype a
type = long [4]
>>> print sizeof(a)
$9 = 32
>>> print sizeof(c)
$10 = 4
>>> print sizeof(&a)
$11 = 8
```

Why not useful? Because in your assignment, you cannot see the source code, so you don't know what the variable names are.
You have to use the registers. In my example above, the function `f1` uses the three arrays as the parameters, named
`p1`, `p2`, and `p3`, so you can still use `print`, but the whole point of this exercise is for you to learn how to inspect
the registers, so let's do that. Step into the `f1` function and try to inspect the variables.

```
>>> print p1
$14 = (long *) 0x7fffffffe9c0
>>> print &p1
$15 = (long **) 0x7fffffffe968
>>> print p1[0]
$16 = 1
```
Notice that you no longer have an array now, it's just a pointer. Since `p1` is the first parameter, we know that it is stored in `%rdi`, 
so let's try printing that out
```
>>> x ($rdi)
0x7fffffffe9c0: 0x0000000000000001
>>> x ($rdi+8)
0x7fffffffe9c8: 0x0000000000000002
```
and also play around with the second parameter (can you explain what's going on?)
```
>>> x ($rsi)
0x7fffffffe9b0: 0x0000000600000005
>>> x ($rsi+8)
0x7fffffffe9b8: 0x0000000800000007
```
Remember that right now we are asking gdb to read an 8-byte number, and what is stored there is actually `00 00 00 05` followed by `00 00 00 06` 
(2 4-byte numbers), so, remember little-endian, this is how you store the number `0x0000000600000005`. 

Now, more on the `x` command. You can type `help x` in gdb to get a quick summary (which is actually useful). The more useful ones are
```
>>> x/x ($rsi+8)   (default, hexadecimal)
0x7fffffffe9b8: 0x0000000800000007
>>> x/d ($rsi+8)   (integer)
0x7fffffffe9b8: 34359738375 
>>> x/u ($rsi+8)   (unsigned integer)
0x7fffffffe9b8: 34359738375
>>> x/t ($rsi+8)   (I doubt you'd ever use this)
0x7fffffffe9b8: 0000000000000000000000000000100000000000000000000000000000000111
```
You can put a number if you want to inspect more than one location
```
>>> x/4x ($rdi)
0x7fffffffe9c0: 0x0000000000000001      0x0000000000000002
0x7fffffffe9d0: 0x0000000000000003      0x0000000000000004
>>> x/2x ($rsi)
0x7fffffffe9b0: 0x0000000600000005      0x0000000800000007
```
The funny thing is, you can actually go backwards (but it will print in forward order, I mean, just take a look)
```
>>> x/-4x ($rdi+32)
0x7fffffffe9c0: 0x0000000000000001      0x0000000000000002
0x7fffffffe9d0: 0x0000000000000003      0x0000000000000004
```
Finally, you can specify how many bytes you want to read. Unfortunately, it's not `bwlq`, it's `bhwg` (I mess up the `w` all the time).
```
>>> x/4xw ($rsi)
0x7fffffffe9b0: 0x00000005      0x00000006      0x00000007      0x00000008
>>> x/4wd ($rsi)
0x7fffffffe9b0: 5       6       7       8
```
The ordering doesn't matter by the way, so the above is not a typo. Anyway, to summarise, the ones I remember using are
```
x - hexadecimal
d - integer
b h w g - 1 2 4 8 bytes
```

### Pushing and Popping Stack Data

Reference: Section 3.4.4, pg. 225 and Section 3.7.1, pg. 275

```
pushq %rbp
```
is equivalent to
```
subq $8, %rsp
movq %rbp, (%rsp)
```
and
```
popq %rbp
```
is equivalent to
```
movq (%rsp), %rbp
addq $8, %rsp
```
For this part, you need to understand what a stack frame is, as pictured below:
![Stack Frame](https://i.imgur.com/u0XYsML.png)


### Caller-Save and Callee-Save Registers

Recall that registers are shared by all procedures, although only one procedure can
be active at a given time. 
When a procedure calls another, we have to make sure that the callee does not
overwrite some register values that the caller plans to use later.

The values in callee-save registers must be preserved by the callee, that is, 
when the procedure is finished, these registers must contain the values it had
when the procedure started. 

One way to ensure this is for the callee to never use these registers, but 
if the callee wants to use these registers, then they can do so by pushing the original value on the stack,
and then popping it before returning.

Callee-save registers are:
* `%rbx`
* `%rbp`
* `%r12-%r15`

All other registers except for `%rsp` are caller-saved registers, that is, they can be modified any function.
It is the responsibility of the caller to preserve the values in these registers.

### Worked example

You can inspect register values using `x/gx $registername`.
Suppose right now we are in function `main`, and we have the following values:
```
%rbp   : 0x7fffffffea10   (this is where you start storing local variables)
(%rbp) : 0x0000555555554720     
%rsp   : 0x7fffffffe9f0
(%rsp) : 0x00007fffffffeaf8
```

After calling `f1`, the next instruction is at `0x00005555555546f4`, so we need to go back 
to that address (once `f1` is completed). Now, stepping into `f1`, we have
```
%rbp   : 0x7fffffffea10       (has not changed)
(%rbp) : 0x0000555555554720   (has not changed)
%rsp   : 0x7fffffffe9e8
(%rsp) : 0x00005555555546f4   (i.e. where we have to back after finishing f1)
```

First line is 
```
push %rbp
```
which does
```
subq $8, %rsp
movq %rbp, (%rsp)
```

so now we have
```
%rbp   : 0x7fffffffea10   (this is where you start storing local variables)
(%rbp) : 0x0000555555554720      
%rsp   : 0x7fffffffe9e0
(%rsp) : 0x00007fffffffea10 (i.e. where we have to back after finishing f1)
``` 

Now, we have saved main's %rbp, so we can overwrite it, with f1's %rbp
(i.e. where f1 local variables should start being stored)
```
mov %rsp, %rbp
```
meaning we now have:
```
%rbp   : 0x7fffffffe9e0  
(%rbp) : 0x00007fffffffea10   
%rsp   : 0x7fffffffe9e0
(%rsp) : 0x00007fffffffea10 
```
and finally move the stack pointer (%rsp) further down:
```
sub $0x18,%rsp
```
(apparently we need 24 bytes) 

What we have now:
```
%rbp   : 0x7fffffffe9e0  
(%rbp) : 0x00007fffffffea10   
%rsp   : 0x7fffffffe9c8
(%rsp) : 0x0000000000f0b2ff (garbage)
```

So, now we are in f1, we will just be doing f1 stuffs ... until we hit the end:
```
leaveq
```
which equivalent to
```
movq %rbp, %rsp
popq %rbp
    which is equivalent to  movq (%rsp), %rbp
                            addq $8, %rsp
```
BEFORE leaveq, we have
```
%rbp   : 0x7fffffffe9e0  
(%rbp) : 0x00007fffffffea10   
%rsp   : 0x7fffffffe9c8
(%rsp) : 0x0000000b00000011 (no idea what this is)
```
and AFTER leaveq, we have
```
%rbp   : 0x7fffffffea10  
(%rbp) : 0x0000555555554720   
%rsp   : 0x7fffffffe9e8
(%rsp) : 0x00005555555546f4
```