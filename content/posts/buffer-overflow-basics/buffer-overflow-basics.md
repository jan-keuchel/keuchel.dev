---
title: "Learning about buffer overflows"
date: 2026-12-06
summary: "Understanding more about how the stack works during function calls and managing to overwrite the return value to hijack the program flow."
---

In the Lecture "IT-Sicherheit" (IT-Security) at the University of Bonn, a section is dedicated to buffer overflow attacks in theory: What they are, how they work.
All is done under a lot of assumptions regarding memory layout and security features being disabled.
The attacks aren't performed practically, so I wanted to try that out.

The goal was the follwoing: Given a simple program that checks if a string read through `stdin` matches a hard-coded password, try to provide a payload that leads to the program jumping into the function that should normally only be called if the password was valid.

## Verifying theory: function calls

First, I wanted to verify the assumptions I had from lecture.
Those are the following:
- When a program calls a function, multiple fings happen:
    - First, the address of the statement after the `call` statement is saved to the stack such that the program can continue to execute at the right place.
    - Second, the current value of `rbp` (the frame pointer) is saved to the stack in order to restore the previous' function stack frame.
    - Third, the `rbp` value is set to that of `rsp` (the stack pointer) to set the starting address of the new stack frame.
    - Fourth, `rsp` is decremented by the amount of bytes needed to store the variables declared in the functions body.
- When exeting a function another series of steps occur:
    - First, `rsp` is set to `rbp` to restore the stack pointer based on the previous' function stackframe.
    - Then, the previous valud of `rbp` is restored by popping the current top-of-stack value into `rbp`.
    - Last, the return address is popped into the instruction pointer `rip` such that the program will continue execution after the line of code that called the function.

### Basics

### Calling a function

### Returning from a function

### Learnings

## Concept behind buffer overflows

### The attack in theory

## Performing the attack

### Issues with ASLR

### How do I provide valid addresses as input?

### A working exploit

### Getting to a error-free program shutdown

## Can I get a shell from this?

### Making it easier to hit the target: NOP-sled
