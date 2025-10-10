# demo
Judith Luna
2025-10-10

- [Texto (Markdown)](#texto-markdown)
- [Matemática](#matemática)
- [Listas](#listas)
- [Figura hecha con R (visible)](#figura-hecha-con-r-visible)
- [Figura desde archivo externo `imagenes-png.png`
  :](#figura-desde-archivo-externo-imagenes-pngpng-)
- [Tabla en Markdown](#tabla-en-markdown)
- [Tabla generada con R (código
  oculto)](#tabla-generada-con-r-código-oculto)
- [Bloques visibles, ocultos](#bloques-visibles-ocultos)

# Texto (Markdown)

Este es un documento de **prueba** con *todo lo pedido*. También podemos
resaltar `código en línea`.

# Matemática

En línea: $E=mc^2$.

Bloque: $$
\sum_{i=1}^n i = \frac{n(n+1)}{2}
$$

# Listas

- Uno
- Dos
- Tres

1.  Paso A
2.  Paso B
3.  Paso C

# Figura hecha con R (visible)

``` r
plot(cars, main = "cars: velocidad vs distancia", xlab = "speed", ylab = "dist")
```

<div id="fig-cars">

![](quarto_files/figure-commonmark/fig-cars-1.png)

Figure 1: Gráfico simple con ‘cars’

</div>

# Figura desde archivo externo `imagenes-png.png` :

![Imagen externa](imagenes-png.png)

# Tabla en Markdown

| Producto | Cantidad | Precio |
|:---------|---------:|-------:|
| A        |        2 |   10.0 |
| B        |        5 |    7.5 |
| C        |        1 |   12.0 |

# Tabla generada con R (código oculto)

|                   |  mpg | cyl | disp |  hp | drat |    wt |  qsec |  vs |  am | gear | carb |
|:------------------|-----:|----:|-----:|----:|-----:|------:|------:|----:|----:|-----:|-----:|
| Mazda RX4         | 21.0 |   6 |  160 | 110 | 3.90 | 2.620 | 16.46 |   0 |   1 |    4 |    4 |
| Mazda RX4 Wag     | 21.0 |   6 |  160 | 110 | 3.90 | 2.875 | 17.02 |   0 |   1 |    4 |    4 |
| Datsun 710        | 22.8 |   4 |  108 |  93 | 3.85 | 2.320 | 18.61 |   1 |   1 |    4 |    1 |
| Hornet 4 Drive    | 21.4 |   6 |  258 | 110 | 3.08 | 3.215 | 19.44 |   1 |   0 |    3 |    1 |
| Hornet Sportabout | 18.7 |   8 |  360 | 175 | 3.15 | 3.440 | 17.02 |   0 |   0 |    3 |    2 |
| Valiant           | 18.1 |   6 |  225 | 105 | 2.76 | 3.460 | 20.22 |   1 |   0 |    3 |    1 |

Primeras 6 filas de mtcars

# Bloques visibles, ocultos

- **Visible** (muestra código y resultado):

``` r
mean(1:10)
```

    [1] 5.5

- **Oculto** (no muestra el código, solo el resultado):

<!-- -->

    [1] 15
