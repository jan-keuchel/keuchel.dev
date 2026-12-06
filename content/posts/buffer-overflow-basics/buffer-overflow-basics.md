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

### Stackframes

The following are my expectations on how programs behave.
During execution, every function has it's own so called "stackframe".
Inside that stackframe, variables local to that function are stored.

These stackframes live -- surprise! -- one the stack.
With memory addresses growing upwards, the stack grows downwards: From high memory addresses to low ones.
This means, that the top-most element of the stack (top-of-stack) is actually at the lowest address out of all stack elements.

This means that for every function being called, a block of memory is reserved below the previously bottom-most chunk.
Somehow, the program has to keep track inside which stackframe it is.
This is done through the two registers `rsp` (stackpointer) and `rbp` (basepointer or framepointer).

`rsp` points to the top-of-stack (lowest address of the stack).
`rbp` points to the starting point of the currently active stackframe (somewhere above `rsp`).
Between the two, live the local variables of a function.

Take the following -- slightly useless -- program:

```C
void h() {
    char c = 'J';
}

void g() {
    h();
}

void f() {
    int a = 4;
    int b = 2;
}

int main() {
    int n = 0;
    f();
    g();
}
```

When it gets executed, first, a stackframe is created for the `main` function.
When `f` gets called, a new stackframe is created for the function (meaning `rbp` is pushed onto the stack, then set to the value of `rsp` and `rsp` is decremented to make space for the variables `a` and `b`).

When the program returns from `f`, the previous stackframe of the `main` function is restored by reverting the changes done to `rsp` and `rbp`.
Calling `g` leads to a stackframe being created for that function.
The stackframe is located where the previous stackframe of `f` was.

Because `h` is called inside `g`, another stackframe is placed below the one for the function `g`.
At that moment, there are three stackframes present and `rbp` and `rsp` are encapsulating the stackframe for the `h` function.
When returning from `h` and `g` the registers `rsp` and `rbp` are restored to the values 

An important note: the values stored on the stack are still present.
They don't get zeroed-out or something when a function returns.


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
