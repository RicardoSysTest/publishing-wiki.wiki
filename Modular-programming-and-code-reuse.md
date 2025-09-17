
### Prototypes
This a standard structure that we are using in our c code.  ([[function prototypes]])
```c
#include <stdio.h>

/* 
** ================================== 
** Porque primero se define la funcion
** y luego se declara el cuerpo. 
** ==================================
*/
int add(int x, int y);
int sub(int x, int y);

int main(){

	printf("%d + %d = %d\n", 4,5,add(4,5));
	printf("%d - %d = %d\n", 4,5,sub(4,5));

	return 0;
}

int add(int x, int y)
{
    return x + y;
}

int sub(int x, int y)
{
    return x - y;
}
```
In Order to have a better code that we can handle and keeping over the time we plan to create our personal lib. 

1. Take the function prototype. from the main file and put in a new file for example `mylib.h`. This is call the header file:
 ```c
	int add(int x, int y);
	int sub(int x, int y); 
 ```
 2. Then we need to take the function definition and puts those in the `mylib.c`:
 ```c
	 int add(int x, int y)
	{
	    return x + y;
	}
	
	int sub(int x, int y)
	{
	    return x - y;
	}
 ```
 3.  Then we need to update or main file: 
 ```c
 #include <stdio.h>
 #include "mylib.h"
 int main(){

	printf("%d + %d = %d\n", 4,5,add(4,5));
	printf("%d - %d = %d\n", 4,5,sub(4,5));

	return 0;
}
 ```
4. Now if do the compilation with this command: `gcc -o app main.c mylib.c` I will have 
   executable code 
```