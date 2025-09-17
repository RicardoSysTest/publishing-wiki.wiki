Data manipulation at binary level

* **Bitwise AND (`&`):** Compares each bit of two numbers. If both bits are 1, the result is 1; otherwise, it's 0. 
It's like a filter that only allows matching bits to pass through. The Bitwise AND operator works as mask to filter out bits
```c
 a      =  01010101
 b      =  00001111
 -------------------
(a & b) =  00000101
```
To be more human readible we can create a function to change string to bin:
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