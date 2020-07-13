# ARBOL-SIMULATOR 3D wiki

Una vez en accedido al menú para crear y visualizar arboles, mediante el boton "empezar", seleccione el modo 3D.

![Selección Modo 3D](https://i.imgur.com/PFp6fCC.png)


Una vez en el modo 3D veremos que aparecen nuevos elementos de interfaz y una vista en color azul en la parte derecha.
En la parte derecha se **visualizaran** los arboles generados por el **L-System**, actualmente hay un árbol pre-cargado.
En el lado izquierdo encontraremos lo siguiente:

- **Nº Iteraciones**: Indica cuantas veces se va ejecutar la sustitución de las reglas.
- **Longitud Inicial**: Especifica en píxeles el largo inicial de las ramas/tronco.
- **Disminución Longitud**: Indica cuanto se va ha conservar del largo en la siguiente iteración, rango desde 1.0 (100%,todo) hasta 0.0 (0%,nada).
- **Ángulo**: Ángulo en grados con el que se efectuaran los movimientos de la tortuga.
- **Grosor Inicial**: Especifica en píxeles el grosor inicial de las ramas/tronco.
- **Disminución Grosor**: Indica cuanto se va ha conservar del grosor en la siguiente iteración, rango desde 1.0 (100%,todo) hasta 0.0 (0%,nada).
- **Axioma**: Cadena de caracteres iniciales.
- **Reglas**: Conjunto de reglas para la generación del árbol mediante L-System, ejemplo:
> "var_1" = "regla_1";   <br/> 
> "var_2" = "regla_2";   <br/> 
> "....." = ".......";   <br/> 
#### Alfabeto de reglas:
* '**F**' -> Dibuja una seccion y avanza.
* '**G**' -> Avanza una seccion sin dibujar.
* '**+**' -> Gira hacia la derecha.
* '**-**' -> Gira hacia la izquierda.
* '**&**' -> Inclinar hacia atras.
* '**^**' -> Inclinar hacia adelante.
* '**\\**' -> Rotar izquierda.
* '**/**' -> Rotar derecha.
* '**[**' -> Guardar posición.
* '**]**' -> Restaurar posición.
* '**\***' -> Crear flor.

#### Imagen Interfaz 🖼️

![Menú Crear y Visualizar Árbol](https://i.imgur.com/J0bq7ki.png)

### Atajos de teclado ⌨️

- Tecla **P**: Devuelve al menú principal.
- Tecla **G**: Guarda el árbol 3D del LSystem en un archivo json. (OJO!!!, debido a un [bug](https://github.com/processing/processing/issues/3775) de Proccesing en la versión 3.X el dialogo se abre detrás del sketch)
- Tecla **C**: Carga un árbol 3D desde un archivo json. (OJO!!! Necesita ajustes)
- Tecla **M**: Activa/Desactiva musica. (Solo menú principal de momento, desactivado por defecto)
- Tecla **E**: Alterna entre la visualización del árbol y el esqueleto del mismo.

### Uso del ratón 🖱️

- **Arrastrar con boton izquierdo**: Gira la vista de la camara.
- **Doble click izquierdo**: Resetea la posición de la camara.

## Código y Sketches

Debido a como processing maneja el código se ha repartido en los siguientes sketches:

### Sketches Generales:
- **ProyectoArbol**: Es el sketch principal, contiene variables globales y una maquina de estado simple para el menu, ademas de el manejo de teclas.
- **PantallaCarga**: Contiene el Splash Screen para indicar que esta cargando.
- **Menu**: Contiene todo el código relacionado con la GUI.
- **Arbol2D**: Contiene la vista del árbol 2D. (Aun no integrada, buscar carpeta Arbol2D y su página el la wiki)
- **Arbol3D**: Contiene la vista del árbol 3D.
### Sketches del L-SYSTEM:
- **LSystem**: Método principal del L-System,contiene los atributos y los metodos para generar el árbol en 3D.
- **LSRegla**: Clase para la gestión de la reglas del L-System.
- **LSTortuga**: Clase que contiene los metodos de "pintado" que corresponden a una tortuga de L-System.

### Ejemplos:

![Ejemplo Pre-Cargado](https://i.imgur.com/lvxFVLk.png)

![Ejemplo Pre-Cargado Esqueleto](https://i.imgur.com/ERDbOmS.png)

![Ejemplo Árbol Random](https://i.imgur.com/FvghnI7.png)

![Ejemplo Animado](https://i.imgur.com/PWOgyte.gif)

### Ejecución
Para el correcto funcionamiento del proyecto haremos lo siguiente:
 * 1.- Descargar el proyecto completo
 * 2.- Descomprimir el proyecto
 * 3.- Cambiar el nombre de la carpeta por el nombre: ProyectoArbol
 * 4.- Entrar dentro de la carpeta y ejecutar el archivo ProyectoArbol(se abrirá Processing)
 * 5.- Ejecutar el proyecto pulsando el botón de play


## Video Turorial: [LINK](https://universidadhuelva-my.sharepoint.com/:v:/g/personal/joseramon_lopez690_alu_uhu_es/ET56MeFhFuZOhAUHvIimrrQBtpKUddZv-iZ0vJavzmDoLw?e=anvuJd)