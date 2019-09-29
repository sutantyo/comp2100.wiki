## Compilation

To compile multiple files:
```
gcc file1.c file2.c -o name
```
Useful flags:
* -S to compile into assembly code
* -g for more debugging info (i.e. it lets you see the C source)
* -g0 for no optimisation
* -c to create object file (not used in 202 afaik)

## Memory and registers

### Sizes of C data types

![Sizes of C data types](https://i.imgur.com/Kq0cRRS.png)

In summary, please remember `b, w, l, q` corresponding to 1, 2, 4, 8 bytes. You also 
have `s` for 4-byte float and `l` for 8-byte double.

### Registers

x86-64 CPU contains 16 general-purpose registers, each storing up to 64-bit. 
```
8bits  16bits    32bits   64bits

%al   -> %ax   -> %eax  -> %rax  (return value)
%bl   -> %bx   -> %ebx  -> %rbx
%cl   -> %cx   -> %ecx  -> %rcx  (4th argument)
%dl   -> %dx   -> %edx  -> %rdx  (3rd argument)
%sil  -> %si   -> %esi  -> %rsi  (2nd argument)
%dil  -> %di   -> %edi  -> %rdi  (1st argument)
%bpl  -> %bp   -> %ebp  -> %rbp  
%spl  -> %sp   -> %esp  -> %rsp  (stack pointer)

%r8b  -> %r8w  -> %r8d  -> %r8   (5th argument)
%r9b  -> %r9w  -> %r9d  -> %r9   (6th argument)
%r10b -> %r10w -> %r10d -> %r10
%r11b -> %r11w -> %r11d -> %r11
%r12b -> %r12w -> %r12d -> %r12
%r13b -> %r13w -> %r13d -> %r13
%r14b -> %r14w -> %r14d -> %r14
%r15b -> %r15w -> %r15d -> %r15
```

### Operands

Operands of an assembly operation are either:
* the source values (constant, register, memory) or 
* the destination location where the result should go to (register or memory). 

There are three types: 
* immediate (constants, e.g. $0x1f), 
* register (r_a),  
* memory 

The most general form for addressing memory is `Imm(r_b,r_i,s)`, where the effective address is 
then computed as `Imm + R[r_b] + R[r_i] * s`, where

* Imm is the immediate offset,
* r_b is the base register
* r_i is the index register
* s is the scale factor, which must be 1, 2, 4, or 8

![Operand forms](https://i.imgur.com/Vbqc4uH.png)

Note that `(%rax)` means you retrieve the value in the address `%rax`, where `%rax` (no brackets) means
that you use the value in `%rax`. I guess you can think of `(%rax)` as dereferencing a pointer.

#### Examples:

* `9(%rax,%rdx)` is (9+ %rax+%rdx)
* `0xFC(,%rcx,4)` is (0xFC+%rcx*4)

###

`mov` simply moves some bytes from one location to another location. The basic `mov` are:

```
movb - move 1 byte
movw - move 2 bytes
movl - move 4 bytes
movq - move 8 bytes

movabsq - move 8 bytes immediate (see rules below)
```

Where can you move (from and to):
* register to register
* register to memory
* ~~register to immediate~~
* memory to register
* ~~memory to memory~~
* ~~memory to immediate~~
* immediate to register
* immediate to memory
* ~~immediate to immediate~~

Rules:
* cannot move from memory to memory
* if you move 1 byte, then you will only change 1 byte of the destination 
* but `movl` is unique: it sets the high-order 4 bytes of the register to 0 (you move 4 bytes to a 8-bytes address, but it obliterates the higher 4 bytes)
* `movq` can only have 32-bit immediate source operand (which is then sign extended to 64-bit for the destination). To have 64-bit immediate value, you need to use `movabsq`. You can use `movq` to move 8 bytes
from one register to another register/memory


Examples:
* `movl $0x4050, %eax` (move 4 bytes, immediate to register)
* `movw %bp, %sp` (move 2 bytes, register to register)
* `movb (%rdi,%rcx),%al` (move 1 byte, memory to register)
* `movb ($-17, (%esp)` (move 1 byte, immediate to memory)
* `movq %rax,-12(%rbp)` (move 8 bytes, register to memory)
* `movabsq $0x0011223344556677, %rax` (move 8 bytes, immediate to register)

These are sign-extend moves i.e. you move to a larger register, then set the higher order bits to
either 0 or 1 (for a negative number). The `z` version is the zero-extend, the `s` version is the sign extend.
Note that there is no `movzlq` version.

```
movzbw, movzbl, movzbq, movzwl, movzwq, 
movsbw, movsbl, movsbq, movswl, movswq, movslq
```

## Arithmetic operations

![arithmetic operations](https://i.imgur.com/d1DtYbh.png)




