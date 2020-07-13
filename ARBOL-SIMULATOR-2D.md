# ARBOL-SIMULATOR 2D wiki
Para crear árboles en 2D hemos creado un algoritmo recursivo, el cuál recive una seríe de parámetros sobre los cuáles construir un árbol en 2 dimensiones.

## Algoritmo recursivo
El algoritmo esta dividido en 4 partes principales:

   1. Cálculo de las carácteristicas básicas que tendra la rama.
      * Grosor de la rama.
      * Grosor que tendrán sus hijas.
      * Color de la rama.
      * Representación de la rama.
   2. Número de ramificaciones de la rama.
   3. Cálculo del tamaño de cada ramaficación así como su posición, ángulo y orientación.
   4. Llamada recursiva.

Para poder conseguir obtener árboles distintos el algoritmo utiliza una serie de variables de ajuste que podemos modificar para obtener árboles distintos.

### Variables de ajuste
   _**Variables de ajuste para la rama**_
   1. **Tamaños**. Número de píxiles que podrán tener las ramas. Tiene dos variables:
      * **tamMaximo**. _Tamaño máximo de la rama principal del árbol._
      * **tamMinimo**. _Tamaño mínimo que puede tener una rama para poder ser representada._

   2. **Ramas**. Número de ramas que pueden nacer de otra. Tiene dos variables:
      * **numRamaxMax**. _Número máximo de ramas que pueden nacer otra._
      * **numRamaxMin**. _Número mínimo de ramas que pueden nacer otra._
   3. **Ángulos**. Rotación que puede tener un rama respecto a la rama anterior. Tiene dos variables:
      * **anguloMax**. _Ángulo de rotación máximo que puede tener una rama respecto a la enterior._
      * **anguloMin**. _Ángulo de rotación mínimo que puede tener una rama respecto a la enterior._
   4. **Proporción de tamaño**. Tamaño que puede tener una rama en función del tamaño de la rama anterior. Tiene dos variables:
      * **propTamMax**. _Propoción máxima de tamaño que puede tener una rama respecto a la anterior._
      * **propTamMin**. _Propoción mínima de tamaño que puede tener una rama respecto a la anterior._
   5. **Proporción de desplazamiento**. Desplazamiento que puede tener una rama sobre de la rama anterior. Tiene dos variables:
      * **propDespMax**. _Proporción de desplazamiento máximo que puede tener una rama respecto a la anterior._
      * **propDespMin**. _Proporción de desplazamiento mínimo que puede tener una rama respecto a la anterior._

   _**Variables de ajuste para el árbol**_

   6. **Tipo de balance**. Este balance viene representado por la variable **tipoBalance**. El árbol puede tener dos tipos, _Automático_ y _Manual_. Para establecer **el modo automático la variable debe ser igual a 0**. Por otro lado, para establecer **el modo manual debe tener valor 1**. 
En el modo automático el algoritmo crea ramas que puedan tener por dirección la izquierda o la derecha, pero no habrá más de un valor de diferencia entre ambas, es decir, siempre que haya un valor par de ramas habrá el mismo número en cada dirección. Si el valor es impar, una de las dos direcciones tendrá una rama más. En contraposición, en **el modo manual se estipulará un _índice de balance_(valor entre 0 y 1)** que indicará la probabilidad que tiene una rama de aparacer a izquierda o a derecha.
  
   7. **Índice de balance**. **ESTA VARIABLE SOLO SE UTILIZA EN EL MODO DE BALANCE MANUAL**. Este índice de peso entre 0 y 1,  indica la probabilidad que tiene una rama de aparacer a izquierda o a derecha. Por ejemplo, si el índice tiene un valor de 0 todas las ramas serán hacía la izquierda. Si el vale 0.5, la probabilidad de una rama aparezca a izquirda o a derecha es la misma.

   8. **Grosor inicial**. El grosor inicial viene representado por la variable **grosorInicial**. Representa el grosor que tendrá la primera rama.

   9. **Índice de grosor**. El indice de grosor viene representado por la variable **indiceGrosor**. Este índice de peso entre 0 y 1,  indica la reducción de grosor que tendrán las ramas respecto a la anterior. Por ejemplo, si el índice tiene un valor de 0.5 (o 50%) el grosor que presentarán las siguientes ramas será la mitad que la rama anterior.


   _**Variables de ajuste para el color**_

   10. **Tipo de color**. El tipo de color viene representado por la variable **tipoColor**. Hay dos tipos de color, **escala de grises** o **RGB**. Para establecer **el modo escala de grises la variable debe ser igual a 0**. Por otro lado, para establecer **el modo RGB debe tener valor 1**. 

   11. **Umbral de diferenciación entre Rama y Hoja**. El tipo de color viene representado por la variable **umbralRamaHoja**. Este umbral tiene un valor entre 0 y 1, que multiplicado por el grosorInicial determina el tamaño por el cúal, se hará la distinción entre una rama y una hoja. Esta distinción es necesaria para poder pintar cada tipo con un colo diferente.

_**Colores del árbol**_
   
12. **Colores en escalas de grises**. Para pintar el árbol y las ramas en escala de grisis hay 4 variables, 2 para las ramas y otras 2 para las hojas. Para determinar el color se establecerá un tono de gris máximo y mínimo para que puedan tener tonos de distintos:
      * **colorMaxHojaI**. _Color de intensidad máximo de una hoja en escala de grises._
      * **colorMinHojaI**. _Color de intensidad mínimo de una hoja en escala de grises._
      * **colorMaxRamaI**. _Color de intensidad máximo de una rama en escala de grises._
      * **colorMinRamaI**. _Color de intensidad mínimo de una rama en escala de grises._

13. **Colores en RGB**. Para pintar el árbol y las ramas en RGB tenemos 12 variables, 6 para las ramas y otras 4 para las hojas. Para determinar el color se estrablecerá un tono para cada canal máximo y otro mínimo para que puedan tener tonos distintos:
     * **colorMaxHojaR**. _Color de intensidad máximo de una hoja en el canal R._
     * **colorMinHojaR**. _Color de intensidad mínimo de una hoja en el canal R._
     * **colorMaxHojaG**. _Color de intensidad máximo de una hoja en el canal G._
     * **colorMinHojaG**. _Color de intensidad mínimo de una hoja en el canal G._
     * **colorMaxHojaB**. _Color de intensidad máximo de una hoja en el canal B._
     * **colorMinHojaB**. _Color de intensidad mínimo de una hoja en el canal B._

     * **colorMaxRamaR**. _Color de intensidad máximo de una rama en el canal R._
     * **colorMinRamaR**. _Color de intensidad mínimo de una rama en el canal R._
     * **colorMaxRamaG**. _Color de intensidad máximo de una rama en el canal G._
     * **colorMinRamaG**. _Color de intensidad mínimo de una rama en el canal G._
     * **colorMaxRamaB**. _Color de intensidad máximo de una rama en el canal B._
     * **colorMinRamaB**. _Color de intensidad mínimo de una rama en el canal B._

## Crea tu árbol

Para poder crear árboles se ha creado una clase llamada **Presets** donde almacenar todas las configuraciones de árboles deseadas. Los presets están dentro del método _**cargarPreset()**_. Para hacerlo de forma sencilla, puedes copiar y pegar cualquiera los ejemplos existentes (todas tienen asignado la variable que representan), y modificarlo a voluntad. En este método puedes configurar todos los variables de ajuste excepto las variables de colores RGB. Éstas están situadas en el método _cargarPresetsColores()_. Por último, es necesario que en la clase **Arbol2D** modifiqueis la variable _**selec**_ que se encuentra en el método **setup()**. La variable debe ser igual a la posición que ocupe vuestro árbol en la lista (si posicionáis las variables por delante del resto, tendréis que poner en la variable selec el valor 1).

### Ejemplos

## Preset 2 - Ejemplo 1
![Preset 2](https://i.imgur.com/FFAFSpB.png)

## Preset 3 - Ejemplo 1
![Preset 3 - Ejemplo 1](https://i.imgur.com/OzOWnkT.png)

## Preset 3 - Ejemplo 2
![Preset 3 - Ejemplo 2](https://i.imgur.com/xkIMn8G.png)

## Preset 4 - Ejemplo 1
![Preset 4 - Ejemplo 1](https://i.imgur.com/xwW3Ke7.png)

## Preset 3 - Ejemplo 2
![Preset 4 - Ejemplo 2](https://i.imgur.com/FLbgPvH.png)

## Video Turorial: [LINK](https://universidadhuelva-my.sharepoint.com/:v:/g/personal/joseramon_lopez690_alu_uhu_es/EUr_jUOjDQ5OtqWQ2p3OmyIBinUGrGrFgzE3Opb5hTzfxA?e=aHhJi3)
