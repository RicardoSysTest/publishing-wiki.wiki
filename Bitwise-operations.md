Data manipulation at binary level

* **Bitwise AND (`&`):** Compares each bit of two numbers. If both bits are 1, the result is 1; otherwise, it's 0. 
It's like a filter that only allows matching bits to pass through. The Bitwise AND operator works as mask to filter out bits
```c
 a      =  01010101
 b      =  00001111
 -------------------
(a & b) =  00000101
```

To be more human readable we can create a function to change string to bin:

```c
char *binString(unsingned short n)
{
	static char bin[17];
	int x;

	for(x=0, x<=16; x++)
	{
		bin[x] =  n & 0x8000 ? '1':'0';
		n <<= 1;
	}

	return (bin);
}
```
- **Bitwise OR (`|`):** Compares each bit of two numbers. If at least one of the bits is 1, the result is 1; otherwise, it's 0. 
It combines the bits from both numbers.

- **Bitwise XOR (`^`):** Compares each bit of two numbers. If the bits are different, the result is 1; if they are the same, the result is 0. 
It highlights the differences between the bits.

- **One's Complement (`~`):** Flips all the bits in a number. If a bit is 1, it becomes 0, and if it's 0, it becomes 1.
```c
/* 
- Bitwise AND (`&`): 


*/
```

```c
/*
	Checksum Calculation:  
	msgAddress   = 1A4
	msg_contents = 00 66 00 04 00 00 00 
	msg_Length = 8 
*/ 
byte Check+sum(word msgAddress, message* msg_contents, byte msgLength){

   byte calc_index; 
   byte CheckSumCalc;
   CheckSumCalc = 0;

   CheckSumCalc = (((msgAddress & 0xF00)|0x800 >> 8) + ((msgAddress & 0x00F0)>>4) + (msgAddress & 0x000F));

   for(calc_index=0; calc_index < (msgLength - 1); calc_index++)
   {
      CheckSumCalc += (((msg_contents.byte(calc_index)& 0xF0) >> 4) + (msg_contents.byte(calc_index)& 0x0F));
   }
   CheckSumCalc += (msg_contents.byte(msgLength - 1) >> 4);
   CheckSumCalc = (~CheckSumCalc + 1);

   return (CheckSumCalc & 0x0F);
}
```


# Paso 1:

```c
#include <stdio.h>

int main(){

	int a = 0xAAAA;
	printf("Value: %d",a);
	return 0;
}
```
Al ejecutar este primer codigo en pantalla veremos como resultado `43690`. Lo que tenemos que hacer es cambiar el formato en que vamos a mostrar nuestro valor en hexadecimal. Para ello le vamos a indicar que nuestro valor debe ser expresado cuando menos en 4 digitos (`$04`) y queremos que nos muestre un valor en hexadecimal (x), de aqui la nueva expresion seria `%04X`
```c
#include <stdio.h>

int main(){

	int a = 0xAAAA;
	printf("Value: %04X",a);
	return 0;
}
```
Paso dos sera convertir este numero a un numero binario. Para ellos necesitamos crear una nueva funcion que nos acepte un valor entero sin signo corto
```c
/*
  This function convert a hex value to string binary
*/
char binString(unsigned short number_hex)
{
	static char bin[17];
	int x; 

	for(x=0, x<=16; x++)
	{
		/*
            0x8000  => 1000 0000 0000 0000 0000
            0xAAAA  => 1010 1010 1010 1010 1010
            ----------------------------------
                    => 1000 0000 0000 0000 0000
        */
		print('n value: %04X\n',(n & 0x8000));
	}
}
```
Al operar con el bitwese `&` el valor 0x8000 solo estamos comparando el bit mas significado con nuestro numero. Si el bit mas significado del parametro de la funcion es igual a uno usaremos un operador ternario para asignar el valor de 1 a nuestro string. Si el bit mas significado es menor 0 asigaremos el caracter de 0. Por ultimo debermos hacer un recorrido de cada bit de nuesto numero para comprarlos, para ellos usaremos el el sifft to left para mover a hacia la izquierda en una posicion cada bit de nuestro numero('a<<1'). 
```c
/*
  This function convert a hex value to string binary
*/
char binString(unsigned short number_hex)
{
	static char bin[17];
	int x; 

	for(x=0, x<=16; x++)
	{
		/*
            0x8000  => 1000 0000 0000 0000 0000
            0xAAAA  => 1010 1010 1010 1010 1010
            ----------------------------------
                    => 1000 0000 0000 0000 0000
        */
		print('n value: %04X\n',(n & 0x8000));
		
		/*
		    0xAAAA  => 1010 1010 1010 1010 1010
            Shift_1 => 0101 0101 0101 0101 0100
        */
		number_hex<<=1;
	}
}
```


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

