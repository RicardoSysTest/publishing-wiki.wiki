The C language's Bitwise Operators work by shifting the bits in a byte, which is a very low level programming concept. 

The operators work like math expressions. X is an integer variable to shift right or left by N bits. The result is saved in integer variable A. 

```c
   #include <stdio.h>
   
   int a,x,n;
   x = 10;
   n = 1;
   a = x >> n;

   println("Shift %d to the left %d times and save in a",x,n,);
```
Zero bits are shifted into the value from the left or right, depending on the operation. Bits shifted off the edge are gone into the ether. In the C++ Programming Language, these operators take on different roles. This is one area where C and C++ differ. This code demonstrates how a bit shift looks at the binary level. I use my bin string function to output a string representing bits in a byte. In the main function, you see the shift take place at line 29. The value of variable A is shifted left one bit position, and the loop repeats 16 times. Pretty. Now I'm going to modify the code so that the shift is two positions. The shift happens a lot faster. At the binary level, shifting bits left one notch doubles an integer value. In this code variable A's value is displayed as it's shifted in the while loop. The loop repeats until the value of variable A exceeds 33,000. How long do you think it takes for the value to surpass 33,000? Run the program to find out. See how each step doubles the value. This code uses the shift right bitwise operator. At line 10, the bits in variable A are shifted one notch to the right. The effect is to cut the value in half. This is an example of bitwise math, and it's much faster than using the division operator on an integer. The division isn't perfect because binary values lack decimal parts. So 15,625 divided by two is more than 7,812,, but you get the idea. By the way, bitwise operators also have assignment operator equivalents. Line 10 can also be written as A shifted to the right one position. This expression shifts the bits in variable A one notch to the right. Back in the original exercise file, take a gander at the bin string function. See line 12? This statement shifts the value in variable N one bit to the left. It's part of the algorithm shown at line 11 for generating a binary string. Now you know how this statement works, and it's another example of how the bit shift operators can be put to practical use.