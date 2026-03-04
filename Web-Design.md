


## Estructuras Web-Responsive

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

img{
    max-width: 100%;
}

article{
    background-color: black;
    color: white;
}
```