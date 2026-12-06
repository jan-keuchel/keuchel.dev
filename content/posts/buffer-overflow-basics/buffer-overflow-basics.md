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
