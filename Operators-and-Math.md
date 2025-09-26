## The C Language

1. Working with Math
2. Using assignment Operators
3. Obeying the order of precedence
4. Working with relation Operators
5. Using Logical Operator
6. [Bitwise Operators](https://github.com/RicardoSysTest/publishing-wiki/wiki/Bitwise-Operators)
7. Shifting Bits
8. Unary Operators

* Vocabulary: Those are the keyword, data types, expressions, operators and functions
		* Keywords:  int, char, while, return
		* Operators: = (equal), != (not equal),  ++(incremental operator)
		* Datatypes are: `char string[]`, `int index` 
		* expresions:  `string[index] != '\0'`,`char string[] = "Greetings, human!"`
		* functions: `main()`, `putchar()`
* Syntax: Describe how everything fits together
* Rules: Express what happens in which order and help maintain consistency
```c
	#include <stdio.h>
	int main(){

		char string[] = "Greetings, human!\n";
		int index;

		while(string[index] !='\0'){
			putchar(string[index]);
			index++;
		}

		return 0;
	}
```

El lenguaje C tiene un vocabulario, reglas y una sintaxis. Cuando deficimos vocabulario tenemos caracteres clave que expresan datatypes, functions, expresions and operators. 
 
* Data types in C could be: 
	  * char
	  * int
	  * void
	  * float
	  * double
* Functions
	* Data type that will be return
	* Name of the function
	* Brackets
	* Inside the brackets Type of parameter used
	* In case that we return value define the value to be return with the keword return
* Expresion
	* Is the stament that when we use operator to express something like  x != 10 or while (y != x)
* Operators
	* incrementarl operator -> ++
	* asigantion --> =
	* comparition operator not equal --> !=
	* comparition operator equal to --> ==