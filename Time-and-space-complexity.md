## Time Complexity (Complejidad Temporal)

La complejidad temporal mide cuánto tiempo tarda un algoritmo en ejecutarse en función del tamaño de la entrada. Ejemplos comunes:
* O(1): Tiempo constante. Ejemplo: acceso directo a un elemento de un array.
* O(n): Tiempo lineal. Ejemplo: recorrer un array con un for.
* O(n²): Tiempo cuadrático. Ejemplo: doble bucle anidado (como en Bubble Sort).
* O(log n): Tiempo logarítmico. Ejemplo: búsqueda binaria.
* O(n log n): Ejemplo: algoritmos eficientes de ordenamiento como Merge Sort o Quick Sort.

## En sistemas embebidos:
Se busca minimizar el tiempo de ejecución para cumplir con restricciones de tiempo real. Algoritmos lentos pueden causar fallos de temporización o comportamientos no deterministas.


## Space Complexity (Complejidad Espacial)
La complejidad espacial mide cuánta memoria adicional necesita un algoritmo para ejecutarse.

## Ejemplos comunes:
* O(1): Uso constante de memoria. Ejemplo: variables simples.
* O(n): Uso lineal de memoria. Ejemplo: arrays dinámicos.
* O(n²): Uso cuadrático. Ejemplo: matrices grandes o estructuras anidadas.

## En sistemas embebidos:
La memoria RAM es limitada (a veces solo unos pocos KB).
Se debe evitar el uso excesivo de arrays grandes, recursividad profunda, o estructuras dinámicas como malloc sin control.

<