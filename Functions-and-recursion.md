## Functions

```c
#include <stdio.h>

int test_create(){
	return 0; 
}

typedef struct{
	 //Decolator that is a function that retunr a integer value
	 int (*fn)();
	 char * name;
}Test;


Test suite[] ={
	{test_create, "test_create"},
}

int main(){

	int len = sizeof(suite)/sizeof(Test);
	for(int i=0; i<len; i++){
		Test test = suite[i];
		int passed = (*test.fn)();

		if (!passed){
			printf("%s PASS\n",test.name);
		}else{
			printf("%s FAIL\n",test.name);
		}
	}
	return 0; 
}
```

```c
#include <stdio.h>

#define TEST(fn){fn, #fn}

int test_create(){
	return 0; 
}

typedef struct{
	 //Decolator that is a function that retunr a integer value
	 int (*fn)();
	 char * name;
}Test;


Test suite[] ={
	TEST(test_create),
}

int main(){

	int len = sizeof(suite)/sizeof(Test);
	for(int i=0; i<len; i++){
		Test test = suite[i];
		int passed = (*test.fn)();

		if (!passed){
			printf("%s PASS\n",test.name);
		}else{
			printf("%s FAIL\n",test.name);
		}
	}
	return 0; 
}
```

## Recursion
Una función recursiva es aquella que se invoca dentro de sí misma. Para que funcione correctamente, debe tener:

* Caso base: una condición que detiene la recursión.
* Llamada recursiva: donde la función se llama a sí misma con un argumento modificado.

### ¿Cuándo usar recursividad?

* Problemas que se pueden dividir en partes más pequeñas (como árboles, listas, etc.)
* Algoritmos como:
   * Búsqueda binaria
   * Fibonacci
   * Recorrido de árboles
   * Backtracking (como el problema de las N reinas)

### Consideraciones

* Cada llamada recursiva consume memoria en la pila de ejecución.
* Si no hay un caso base, puede causar un desbordamiento de pila (stack overflow).
* A veces, una solución iterativa (con bucles) es más eficiente.