## Unit 4.1 - Machine Language Overview

The CPU executes the instructions that are loaded by the program into memory, one by one in order, and the output data from the cpu is stored in the memory. The program counter will help with conditional execution. The addressing well tell the hardware what to operate on.

He just kinda talked about how machine languages work, which already makes sense to me.

## Unit 4.2 - Machine Languages: Elements

### Machine operations
![image](https://user-images.githubusercontent.com/16388068/186052443-0c23ed3d-7929-4fb2-930e-39bf7bfb4aa3.png)

Not a whole lot here I didn't already know, moving along.

## Unit 4.3 - The Hack Computer and Machine Language

So just an overview of the fantasy hack machine language, doesn't seem very straight forward. Overall I'm going to have to just use it, the notes won't help me here.

## Unit 4.4 - Hack Language Specification

This video explains the mapping of the binary instructions to the mnemonic equivalents. Here's the complete specification, it's veyr short and sweet :)

![image](https://user-images.githubusercontent.com/16388068/186058285-ec3d7d69-fe71-41fd-bbbc-6ea7585e7dd0.png)

They asked me a quiz, what does 1111010101101100 map to given the chart above?

I'll work backward just to organize everything.

jump 100 = if out < 0 jump (JLT)  
dest 101 = A register and RAM[A] (AM)  
comp 010101 = if a=0 then D|A else if a=1 D|M

AM=D|M;JLT

### An example Hack program

![image](https://user-images.githubusercontent.com/16388068/186059076-aec84c9e-63f0-4976-81a7-ab549ad3e238.png)

![image](https://user-images.githubusercontent.com/16388068/186059139-c955e21c-188a-400e-8bd8-68402d2e810b.png)

## Unit 4.5 - Input / Output

Just some general overview of the inputs and outputs I guess, easy?

![image](https://user-images.githubusercontent.com/16388068/186059354-e7c2def9-ff8a-4d64-876e-fa8738f70cc4.png)

![image](https://user-images.githubusercontent.com/16388068/186059676-87fa0e59-ecb7-4bd8-8865-94f4a63d40d9.png)

Looks like you have to draw the screen directly to memory, on and off bits positionally :P - That's pretty funny but I like it.

