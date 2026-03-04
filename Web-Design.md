


## Estructuras Web-Responsive

### Display

### Floats
La propiedad float nos permite crear retículas para crear dos bloques uno a lado del otro. Sin embargo, los bloques que flotan no se llevan del todo bien con los elementos que no flotan, así que es necesario que se combinen con otras técnicas que ahora veremos. 

Primero partiremos el problema de tener un alto fijo. Cuando hacemos esto dentro de un contenedor el texto arrevasara al contenedor y sobresaldra
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Document</title>
</head>
<body>
    <div class="content">
        <div class="principal box">
            <article>
                <h2>Principal</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
            </article>
        </div>
    </div>
</body>
</html>
```
```css

.box{
    height: 200px;
    background-color: wheat;
    border: 2px solid blue;
    padding: 5px;
}

.principal{
    width: 100px;
}
```
Si usamos la propiedad `overflow: hidden` el contenido excedente se ocultara, los parametros que le podemos dar a overflow seran: scroll, hidden, auto y visible. 
  
```css
.box{
    height: 200px;
    background-color: wheat;
    border: 2px solid blue;
    padding: 5px;
}

.principal{
    width: 100px;
    overflow: hidden;
}
```
Ahora coloquemos un segundo elemento de bloque. Para hacer que un bloque se situe a lado de otro bloque agregaremos la propiead de float y les diremos que floten hacia la izquierda:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Document</title>
</head>
<body>
    <div class="content">
        <div class="principal box">
            <article>
                <h2>Principal</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
            </article>
        </div>
        <div class="secundario box">
            <article>
                <h2>Secundario</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
            </article>
        </div>
    </div>
</body>
</html>
```

```css

.box{
    background-color: wheat;
    border: 2px solid blue;
    float: left;
    width: 200px;
}
```
Si hacemos que estos elementos floten a la derecha, haremos que estos elementos se intercambien entre si ademas de colocarse a la derecha. Cambiemos nuestro ejemplo con la siguiente estructura y les colocaremos una clase llamada parrafo. Daremos una ancura del 50% y diremos que floten a la derecha.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Document</title>
</head>
<body>

        <div>
                <p class="parrafo">Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
                <p class="parrafo">Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
        </div>
</body>
</html>
```
```css

div{
    background-color: wheat;
    border: 1px solid black;
}

.parrafo{
    float: left;
    width: 50%;
}
```
Lo que ha pasado aqui es que el div contenedor ha colapsado. Para ello tendremos que limpiar los floats para ellos le diremos al div contenedor que tenga un `overflow: hidden`:
```css

div{
    background-color: wheat;
    border: 1px solid black;
    overflow: hidden;
}

.parrafo{
    float: left;
    width: 50%;
}
```

### Estructuras Flexibles
Para conseguir una estructura que se adapate a los diferentes tipos de pantalla usamos las anchuras en porcentaje. 
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="style.css">
    <title>Document</title>
</head>
<body>
    <div class="content">
        <div class="principal box">
            <article>
                <h2>Principal</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
                <img src="img/comunication.jpg" alt="">
            </article>
        </div>
        <div class="secundario box">
            <article>
                <h2>Principal</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Vel, molestiae! Atque, debitis distinctio sint vel magnam necessitatibus corporis ullam incidunt magni non saepe cum. Placeat excepturi animi cumque aut. Est?</p>
            </article>
        </div>
    </div>
</body>
</html>
```
```css

.content{
    display: flex;
    gap: 10px
}

.box{
    border: 2px solid blue;
    padding: 5px;
}

.principal{
    width: 60%;
}

.secundario{
    width: 40%;
}

article{
    background-color: black;
    color: white;
}
```
Para el caso de las imagenes habra un punto en el que al redimensionar la ventana la imagen sera mayor que la ventana haciendo que la imagen salga del conetendor. Para evitar esto diremos que todas las imagenes tendran una anchura del 100%
```css
img{
    max-width: 100%;
}

.content{
    display: flex;
    gap: 10px
}

.box{
    border: 2px solid blue;
    padding: 5px;
}

.principal{
    width: 60%;
}

.secundario{
    width: 40%;
}

article{
    background-color: black;
    color: white;
}
```