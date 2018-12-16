# WIP dec 16, '18
## Overview 
My objective is to write an assembly program that counts the number of unique words in a text file whose name is provided as an argument. 

As a first step towards that goal, the program would need to access command line arguments. This first program is all about understanding how to access command line arguments using x86_64 Linux assembly. 

If you are new to assembly programming, I suggest this guide as a starting point to get up to scratch: [https://github.com/0xAX/asm](https://github.com/0xAX/asm). 

### What is a command line argument 
Command line arguments are textual inputs the program users includes on the command line while executing a program. For example, if there is an executable program named `a.out`, it can be run on a Linux system from the command line with the command
```
$ ./a.out
```
Further to that, "command line arugments" can be included after the executable name. For example, 
```
$ ./a.out 1 2 3
```
In this case, there are three arguments: 1, 2 and 3. 

### Where are the Command Line Arguments Stored when the Executable is Run
