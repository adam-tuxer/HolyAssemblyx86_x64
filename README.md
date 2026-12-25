# HolyAssemblyx86_x64

HolyAssembly x86_64

A small assembly-style programming language for learning how computers work.

Philosophy: nothing happens behind your back. One line is one action.

Version 0.1 is an interpreter written in Python. It does not compile to x86_64 machine code yet.

Running

You need Python 3.

sh
python3 holyasm.py factorial.holy
python3 holyasm.py factorial.holy --step   # step by step
Basics
Registers r1–r8 hold whole numbers. They all start at 0.
A label is a name followed by a colon, on its own line, for example loop:.
A comment starts with ;.
Commands

In the table, r is a register, while x and y are registers or numbers.

Command	What it does

mov r, x	puts x into r
add, sub, mul r, x	adds, subtracts, multiplies
div r, x	divides, rounding down
mod r, x	remainder of a division
cmp x, y	compares x with y
jmp label	always jumps
je, jne label	jumps if x = y, x ≠ y
jl, jle label	jumps if x < y, x ≤ y
jg, jge label	jumps if x > y, x ≥ y
call label, ret	calls a function and returns from it
push x, pop r	puts on the stack and takes off the stack
input r	asks for a whole number
print ...	prints numbers and quoted text
show	shows all registers
vow x >= y	a promise: the program stops if the condition is false
halt	ends the program

vow supports ==, !=, <, <=, > and >=.

Example
    mov r1, 1
loop:
    print r1
    add r1, 1
    cmp r1, 5
    jle loop
    halt

Output: the numbers from 1 to 5.

Roadmap
memory and arrays
file handling
a compiler to x86_64
later: a standalone assembly-style language, independent of Python, added to TempleOS

SOON!!!
