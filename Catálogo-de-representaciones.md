# Catálogo de representaciones.
> [Volver al contenido](https://github.com/juancpenaurbina/ModeloUsos/wiki/Visor-del-modelo-de-estructura-urbana-(MEU))

***

El catálogo de representaciones del Visor MEU tiene como objetivo asignar símbolos a los tipos de representaciones que éste contiene. Los tipos de expresiones geográficas en algunos casos se dividen en un conjunto de categorías, en este caso, el conjunto de categorías se asocia a un conjunto de símbolos. Este catálogo es inspirado en el catalogo de representaciones del mapa de referencia para el Distrito Capital, versión 3.1. 
De esta manera cualquier usuario podrá implementar una representación exacta a las observadas en el Visor MEU en cualquier software de sistema de información geográfica (SIG).

## Definiciones y abreviaturas.

Tipo de expresión geográfica: Conjunto de datos que difieren de la manera en que son representadas en el espacio (polígonos, puntos y líneas).

Conjunto de categorías: hace referencia al nivel de agregación de los polígonos, en las demás expresiones geográficas no aplica esta categorización.

Símbolo: representación asociada a un tipo de expresión geográfica y conjunto de categorías. Define las propiedades de la representación (relleno color, línea borde, línea borde color, entre otras).

En la tabla 1 se muestran los símbolos asociados a las diferentes expresiones geográficas que utiliza el visor MEU.


**Tabla 1. Expresiones geográficas y sus respectivos símbolos.**

| Expresión   geográfica |   Conjunto de categorías   |                Símbolo                | Ejemplo |
|:----------------------:|:--------------------------:|:-------------------------------------:|:-------:|
|        **Polígono**    | Manzanas, lotes y terrenos | Color de relleno: Yucca Yellow, tamaño   línea de borde: 0,00, color de   línea de borde: Sin Color   |  ![Manzanas](https://github.com/juancpenaurbina/Usos/blob/master/Manzanas.png)       |
|              **Polígono**          |      UPZ y Municipios      | Color de relleno: Apatite Blue, tamaño   línea de borde: 1,00, color de   línea de borde: Gray 60%        |![UPZ](https://github.com/juancpenaurbina/Usos/blob/master/UPZ.png)         |
|          **Línea**     |          No aplica         | Color: Black, tamaño de   línea: 1,00   | ![Linea](https://github.com/juancpenaurbina/Usos/blob/master/Linea.png)        |
|         **Puntos**     |          No aplica         | Color: Dark Umber, tamaño:   4,00, ángulo:   0,00 |      ![puntos](https://github.com/juancpenaurbina/Usos/blob/master/Puntos.png)   |

## Representación de variables

La representación de las variables utilizadas en los modelos se debe realizar en la rampa de color Viridis. ![Rampa de color](https://github.com/juancpenaurbina/Usos/blob/master/Viridis.PNG)

***

> [Volver al contenido](https://github.com/juancpenaurbina/ModeloUsos/wiki/Visor-del-modelo-de-estructura-urbana-(MEU))