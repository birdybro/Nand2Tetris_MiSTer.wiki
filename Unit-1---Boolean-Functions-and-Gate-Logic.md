Module 1 (I thought it was called unit 1??)

intro to boolean algebra (uhoh), learn how boolean functions can be implemented using logic gates, then how to specify gates and chips using HDL, and how to simulate the behavior using a hw sim, all for some background on how do things.

This is all in text so far, I had to add files to the `course_files/Week 1` folder that I may need to reference. These are excerpts from their book apparently (the course is free and open source I believe, might be kosher to do it here, i dunno, guess we'll find out?) They say I should read these documents, then say I don't need to read them back to back, so confusing lol... Why do I get hung up on this stuff though, move forward plz.

Filenames must exactly match the nand2tetris/projects/01 folder's names. filenames are case-sensitive for testing and grading, so get that part right!!!

## Unit 1.1: Boolean Logic

Boolean values can be:

False or True  
No or Yes  
0 or 1

We'll use 0 and 1 cuz it's better. 

### Boolean operation examples

First example is the AND operation!

`(x AND y)` or `x (he has like a triangle/arrow with only 2 sides pointing up for some reason sorta like ^) y`

| x | y | AND |
| - | - | --- |
| 0 | 0 | 0   |
| 0 | 1 | 0   |
| 1 | 0 | 0   |
| 1 | 1 | 1   |

So AND only returns 1 if both values are 1. kewlio - 

Next is the OR operation (if any one of the inputs are true, then it's true, only time it's false is if both are false):

| x | y | OR |
| - | - | -- |
| 0 | 0 | 0  |
| 0 | 1 | 1  |
| 1 | 0 | 1  |
| 1 | 1 | 1  |

Next si the NOT operation `NOT(x)`

| x | NOT |
| - | --- |
| 0 | 1   |
| 1 | 0   |

So like `~` in verilog/systemverilog, but `NOT` in VHDL. kewehll

### Boolean Expression examples

Boolean expressions are combinations of boolean operations (e.g. `NOT(0 OR(1 AND1))=`). He asks to evaluate it, 1 and 1 is 1, 0 or 1 is 1, not 1 is 0. The answer to `NOT(0 OR(1 AND1))=` is `0` (I think), see if I'm right... I was right!!! :D

quiz is `1 AND (0 OR (NOT (1)))` next... The answer to this is... Not 1 = 0, 0 or 0 = 0, 1 AND 0 = 0. The answer should be 0! CORRECT you will be assimilated hooman. Nice!

### Boolean Function examples

`f(x, y, z) = (x AND y) OR (NOT(x) AND z)`

Use x y and z as inputs, if i feed a 1 or 0 into any of these, it will change the result. I'll calculate all of these to try and get some repetition learning in:

| x | y | z | f |
| - | - | - | - |
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

I *think* this is right, let's see the result...

I GOT IT RIGHT!! :)

### Boolean Identities

commutative laws examples:
* (x AND y) = (y AND x)
* (x OR y) = (y OR x)

associative law examples:
* (x AND (y AND z)) = ((x AND y) AND z)
* (x OR (y OR z)) = ((x OR y) OR z)

distributive law examples:
* (x AND (y OR z)) = (x AND y) OR (x AND z)
* (x OR (y AND z)) = (x OR y) AND (x OR z)

De Morgan law examples (this one confuses me a little, but i got it after a sec):
* NOT(x AND y) = NOT(x) OR NOT(y)
* NOT(x OR y) = NOT(x) AND NOT(y)

They quizzed me on what the results should be to prove De Morgan's Law, and I passed, correct on both answers :)

### Boolean Algebra

`NOT(NOT(x) AND NOT(x OR y))`  
Apply De Morgan's law and:  
`NOT(NOT(x) AND (NOT(x) AND NOT(y)))`  
Apply associative law:  
`NOT((NOT(x) AND NOT(x)) AND NOT(y))`  
the phrase `NOT(x) AND NOT(x)` can be simplified to just `NOT(x)` because like `1 AND 1` is the only way to get 1 and the only way to get that is `NOT(0)` which x are the same, so if x is ever 0 then this will always be 1, so it's the same thing. He explains it some other academic'y way that I don't find easy to understand. It's called the law of idempotence though or something so we'll do that below:  
`NOT(NOT(x) AND NOT(y))`  
Apply De Morgan's Law again:  
`NOT(NOT(x)) OR NOT(NOT(y))`  
Apply double negation law (don't know what that is but lol he's saying it, thought this was a no pre-reqs course damnit!!):  
`x OR y` (wtf)

