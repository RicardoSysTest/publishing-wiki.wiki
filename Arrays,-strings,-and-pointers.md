## Arrays
Un array (o arreglo) en C es una colección de elementos del mismo tipo almacenados en ubicaciones de memoria contiguas. Se usa para almacenar múltiples valores bajo un mismo nombre de variable.

```c
#tipo nombre_array[tamaño];

int numeros[];

char letras[5];
```

## Strings
* Declared as an array: `char string[]`
* Square brackets are empty if immediately assigned
* Square brackets specify a size for the string, plus one for the null character(`\0`).

```c
#include <stdio.h>

int main(){
	char password[] = "spatula";
	printf("The password is %s\n",password);
	return (0);
}
```
If we can use a user input words we can use `scanf` but if the word will have more that one word w need to use other function like `fgets`: 
```c
#include <stdio.h>

int main(){
	char name[15]; /*Room for 14 Characters*/
	
	printf("Whats your Name %s\n");
	scanf("%s",name);
	printf("You are %s.\n",name)
	
	return (0);
}
```
The function `fgets()` use the structure fgets(`variable_name`,`maximum_number_of_character_to_read`,`standard_input or stdin`)
```c
#include <stdio.h>
int main(){
	char input[64]; /* 63 characters plus null */

	printf("Instructions: ");
	fgets(input, 64, stdin);
	puts("Thanks you! Here are your intructions: ");
	puts(input);
	
	return (0);
}
```

## Pointers
Pointer is a *variable-like* reference that holds  a memory address to another variable, array, etc. Some tasks are performed more easily with pointer `* = indirection operator (value at address)`
```c
#include <stdio.h>
int main(){

	//In c a variable will have addres and value
	int age = 21;

	/*
	*We use the p format to display an address.
	*and amperstand is the address of operator
	*/
	printf("address of age: %p\n",&age);
	// Value of variable age
	printf("address of age: %d\n",age)

	return 0;
}
```
Now we can create a pointer
```c
#include <stdio.h>
int main(){

	//In c a variable will have addres and value
	int age = 21;
	// To create a pointer we need to use the same type variable and
	// the direction operator as comnventio we use pname_varible
	int *pAge = &age

	/*
	*We use the p format to display an address.
	*and amperstand is the address of operator
	*/
	printf("address of age: %p\n",&age);
	//Display the value of the addres, our pointer will have anddres
	//but the value store in the pointer will be the adrres of age
	printf("address of pAge: %p\n",pAge);
	// Value of variable age
	printf("address of age: %d\n",age);
	// Acces to the value of the stored address.(ve a la localidad de memoria y dame el valor que tienes guardado)
	printf("value at stored address: %d\n",*pAge);

	return 0;
}
```
We can pass a pointer as argument to the function

```c
#include <stdio.h>

void printAge(int age){

	printf("You are %d year old",age);
}

int main(){

	//In c a variable will have addres and value
	int age = 21;

	/*
	*We use the p format to display an address.
	*and amperstand is the address of operator
	*/
	printf("address of age: %p\n",&age);
	// Value of variable age
	printf("address of age: %d\n",age)

	printAge(age);

	return 0;
}
```
Pass pointer as parameter:
```c
#include <stdio.h>

void printAge(int *pAge){

	printf("You are %d year old",*pAge);
}

int main(){

	//In c a variable will have addres and value
	int age = 21;
	// Good paracti to assign null if declaring a pointer
	int *pAge = NULL;
	pAge = &age;
	/*
	*We use the p format to display an address.
	*and amperstand is the address of operator
	*/
	printf("address of age: %p\n",&age);
	// Value of variable age
	printf("address of age: %d\n",age)

	printAge(pAge);

	return 0;
}
```