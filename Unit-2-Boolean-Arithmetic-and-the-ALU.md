## Unit 2.1 - Binary Numbers

I know a lot of how this works so only going to take notes on things that are new to me. He brings up negative numbers in binary with half of it. He's vaguely alluding to unsigned versus signed numbers I think... To find what a binary number is in decimal he takes 87 as the example, deoncstructs it by finding the largets number that fits in it from the binary set and going on down, etc... I am asked about 99 so...

`99 = 64 + 32 + 2 + 1` which is `1100011`. Stuff I knew already, but good to get a refresher and see if any new method was shown.

## Unit 2.2 - Binary Addition

How to do addition of binary numbers directly without converting them to decimal? He shows an example of starting the right-most digit and then you have to carry the 1, etc... It's kind of the same thing in binary, but he says it will be easier. 1+1 in binary up and down you don't do 2, you carry the one to the next position, so you keep carrying and adding on up! :P This is stuff I kinda new intuitively because of things like overflow and all that as a concept. Cool!

I'm asked a question here to show I know what it's showing me:
```
11111
01111101 +
00110110 =
10110011
```
And I got it right. It was a little mind-bending at the carry 1 over 1 and 1, but that's like... you just set it to 1 and carry it on up, which makes sense.

Now he's going to bring up overflow. If the carry that needs to go to the left of the size of the word, it will just ignore it usually. Sometimes in some computers it might actually wrap around push everything to the left but put the carry to the right. If you exceed the word size, then the result you get is not the true number but a truncated one.

### Adders

1. Half Adder - adds two bits
2. Full Adder - adds three bits
3. Adder - Adds two numbers

Half adder is taking 2 bits (a, b) and the output is the carry. So looks like you can make a chip that has two inputs (a,b) and two outputs (sum,carry). So I'll make that one now... This is the desired output:

```
|   a   |   b   |  sum  | carry |
|   0   |   0   |   0   |   0   |
|   0   |   1   |   1   |   0   |
|   1   |   0   |   1   |   0   |
|   1   |   1   |   0   |   1   |
```

and the code to achieve this is probably like an XOR --> sum and an AND --> carry?

```
CHIP HalfAdder {
    IN a, b;    // 1-bit inputs
    OUT sum,    // Right bit of a + b 
        carry;  // Left bit of a + b

    PARTS:
    Xor (a=a, b=b, out=sum);
    And (a=a, b=b, out=carry);
}
```

Success! :) The full adder is next X_X

```
|   a   |   b   |   c   |  sum  | carry |
|   0   |   0   |   0   |   0   |   0   |
|   0   |   0   |   1   |   1   |   0   |
|   0   |   1   |   0   |   1   |   0   |
|   0   |   1   |   1   |   0   |   1   |
|   1   |   0   |   0   |   1   |   0   |
|   1   |   0   |   1   |   0   |   1   |
|   1   |   1   |   0   |   0   |   1   |
|   1   |   1   |   1   |   1   |   1   |
```

So this one is a bit confusing but I think I can get it... Essentially the sum is (at the end of things) either an Xor or an XNor operation. The carry is either And or an Or operation. So I need a way to get em to that point but it has 3 inputs which is weird. Actually, not too bad, remember the Mux chip? ;) Just need to use a Mux for column a to select, and then a b in, and i guess the out might be something I'll have to pipe into something else to separate the carry and sum? I'll have to test that out let's see... Since the sum row is either Xor or Xnor (apparently they dont' have a built in Xnor, I forgot I made it out of 5 nand for fun lol), so I'll take the output of the xor of b and c and negate it for an Xnor sum output, and mux that to select the proper sum set of rows in the truth table. Then do the same thing but with And and Or operations into a Mux for the carry.

```
CHIP FullAdder {
    IN a, b, c;  // 1-bit inputs
    OUT sum,     // Right bit of a + b + c
        carry;   // Left bit of a + b + c

    PARTS:
    Xor  (a=b, b=c, out=XorSum);
    Not  (in=XorSum, out=XnorSum);
    Mux  (a=XorSum, b=XnorSum, sel=a, out=sum);
    And  (a=b, b=c, out=AndCarry);
    Or   (a=b, b=c, out=OrCarry);
    Mux  (a=AndCarry, b=OrCarry, sel=a, out=carry);
}
```

And it works! :)