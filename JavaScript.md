
Aprenderemos las bases del lenguaje

# Introduccion
JavaScript nace como un lenguaje que se usa en el navegador web, pero hoy en dia lo podemos usar afuera como en una aplicasion de escritorio o servidor. Para poder tener un poco mas nocion de esto vamos a usar `nodejs` para usarlo como si estuvieramos usando python o c.  Por el momento no entraremos en detalle pero nos enfocaremos en crear un proyecto de node para usarlo Javascript en un consola.

## Set-Up (Configuracion del proyecto)

1. Inicializa un proyecto de node con el comando:
```bash
npm init -y
```
2. Creamos una carpeta llamada `src` por la abraviacion de source  y dentro creamos un nuevo archivo llamado `index.js`  y dentro vamos a escribir nuestra primer linea de codigo en java script que sera nuestro hello world:
```js
   console.log("Hello World");
```
3. Para ejecutar este archivo en la consola escribimos el siguiente comando:
```bash
   node src/index.js
```
4. Vamos a instalar una dependencia de desarrollo llamada `nodemon`, el cual nos va a ayudar a ejecutar el codigo cada que loe ejecutamos:
```bash
   npm i nodemon -D
```
5. Una vez instalados usaremos el siguiente comando para ejecutar constamente nuestro codigo: 
```bash
   npx nodemon src/indes.js
``` 
 El comando npx es necesario cuando tenemos modulos que hemos instalado localmente.

6. Para evitar estar re-escribiendo contamente en el package json vamos a escribir nuestor propio scrib:
```js
   "scripts":{
   "dev":"nodemon src/index.js"
},
```
 Y ahora tendemos que escribir el comando `npm run dev`

## Tipos de datos
```js
   /*=== TIPOS DE DATOS ===*/
   // Numeros (Number)
   console.log(10000);       //Enteros
   console.log(3.141516);    //Decimales
   console.log(-2.3);        //Negativos

   // String ==> Cadena de caracteres
   console.log("This is a string");  // Comidllas dobles
   console.log('This is a string');  // Comillas simples "I'm"

   // Booleanos o logico (Boolean)
   console.log(true);
   console.log(false);

   // Arreglo (Array)
   console.log(['joe', 'ryan', 'martha']);
   console.log([1,2,3]);
   console.log([true, false, true, false]);

   //Objetos (object) => Representacion de un objeto en la vida real
   console.log({
       "name": 'Ryan',
       "peso":  82.6,
       "edad": 39,
       "altura": 1.76,
       "hombre": true,
       "friends": ['Miguel', 'Roberto', 'Elsa']
   });
```

## Variables

## Fuente de Informacion
* [Tu Primer aplicacion de Nodejs desde Zero](https://www.youtube.com/watch?v=OVESuyVoPkI&t=135s)
* [Javascript para Principiantes](https://www.youtube.com/watch?v=RqQ1d1qEWlE&t=900s)