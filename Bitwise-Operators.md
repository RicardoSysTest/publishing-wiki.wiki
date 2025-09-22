
The C language has six Bitwise Operators that work with integer values to manipulate them at the binary level. 

The four covered in this video are: 

1. Bitwise AND(&): 
2. Bitwise Inclusive OR (|): 
3. Bitwise Exclusive OR(^): 
	Be aware that the carrot or hat character is the Bitwise exclusive OR operator. In many programming languages, this is the power or exponentiation operator, not so in C, which uses a function to raise a value to a specific power
4. One's compliment(~): 

To demonstrate how these Bitwise Operators work, I'm using a function in the exercise files called binString. It takes an integer value as input and returns a string of ones and zeros to represent bits in a value. 
```c
#include <stdio.h>

/*convert an integer into a string of 1s nad 0s*/
char *binString(unsigned short n)
{
	static char bin[17];
	int x;
	
	for(x=0; x<16; x++)
	{
		bin[x] = n & 0x8000 ? '1':'0';
		
		n <<= 1;
	}
	
	/*In the charr array bin set the position number 17 as null character*/
	bin[16] = '\0';
	
	return (bin);
}
```

The main function demonstrates the Bitwise AND Operator at line 28. Like its logical operator counterpart, the <span style="color: green;">Bitwise AND test is true only when both bits at the same position in a value are set, or they're equal to one</span>. The hexadecimal values tested or assigned lines 23 and 24. Run the program. 

```c
int main(){
	unsigned short a,b,c;
	
	a = 0xAAAA;
	b = 0x00FF;
	
	printf("Start: %04X - %s\n",a,binString(a));
	printf("     & %04X - %s\n",b,binString(b));
	
	/*Bitwise AND Operator*/
	c = a & b;
	printf("  End: %04X - %s\n",c,binString(c));
}
```

You see that only those bits that match up between hex value AAAA and value 00FF fall through to the final value. The Bitwise AND Operator works as a mask to filter out bits. (<span style="color: red">00FF por ejemplo filtra el primer byte<span>)

![[Pasted image 20250922130150.png]]

 I'll modify the code to demonstrate the Bitwise OR Operator. Because either bit can be one, the result is that all the bits that are set to one fall through to the final value. 

![[Pasted image 20250922130845.png]]
 
 The Bitwise Exclusive OR operator evaluates bits based on their differences. When the bits are different, zero and one or one and zero, the result is one. When the two bits are the same, one and one, or zero and zero, the result is zero. Let me update the code. And run. And you see how when the two bits are one and zero, the result is one.  If they're both the same, the result is zero. 
 
 ![[Pasted image 20250922131345.png]]
 
An interesting effect of the Exclusive OR Operation is that if you use the same value twice, you end up with the original value. Let me show you what this means. So I'm reapplying the result to the resulted value. I know that doesn't make sense, but it will when you see the output. And ignore the duplicate end statements. You see that once you get this value, but then when you apply it again, you get the original value. 

![[Pasted image 20250922131610.png]]

The One's complement as a unary operator, meaning it needs only one argument as shown in this exercise file. At line 26, the One's complement is applied to variable A with the results stored in variable B. Run to see how it affects the bits in the value. 

```c
int main(){
	unsigned short a,b;
	 a = 0xAAAA;
	 printf("Start: %04X - %s\n",a,binString(a));
	 b=~a;
	 printf("End: %04X - %s\n",b,binString(b));
	 return(0);
}
```

And you see that each bit is flipped. Not every programming language features operators that manipulate data at the binary level. This feature is one reason why C is considered a mid-level programming language.

![[Pasted image 20250922132230.png]]

