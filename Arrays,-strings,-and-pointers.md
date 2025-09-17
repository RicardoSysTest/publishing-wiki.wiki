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