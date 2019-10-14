### Pushing and Popping Stack Data

Reference: Section 3.4.4, pg. 225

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
(where variables should start being stored)
```
mov %rsp, %rbp
```
%rbp   : 0x7fffffffe9e0  
(%rbp) : 0x00007fffffffea10   
%rsp   : 0x7fffffffe9e0
(%rsp) : 0x00007fffffffea10 
```




```
push %rbp
mov  %rsp, %rbp
sub  $0x18, %rsp
mov  %edi,-0x14(%rbp)
```

```
leaveq
```
equivalent to
```
movq %rbp, %rsp
popq %rbp
```

