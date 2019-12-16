# Proyecto Pro-Planeta
Éste proyecto consiste en un juego elaborado en Java, utilizando la plataforma de JavaFX para gráficos.

## Jugabilidad

El objetivo del juego es recoger distintas basuras que van apareciendo en un mapa que se desplaza constantemente, y llevarlas al vagón indicado según la clasificación de basura.

* **Basura orgánica**: Vagón verde.
* **Basura plástica**: Vagón rojo.
* **Basura de vidrio**: Vagón azul.
* **Basura de papel**: Vagón amarillo.

El camión con los vagones cuenta con un tanque de combustible que se va vaciando conforme progresa el juego. La basura orgánica se recicla como combustible orgánico. Los demás tipos de basura le dan puntos al jugador.

## Controles

El juego cuenta con controles por medio del teclado y pantalla táctil

* **Movimiento**: Flechas de dirección/DPad.
* **Recoger basura**: Tecla S/Botón táctil A.
* **Dash**: Tecla D/Botón táctil B.

## Creditos
* Víctor Vera (<victor.vera@uabc.edu.mx>)
* Haosheng Feng (feng.haosheng@uabc.edu.mx)
* Leonardo Meléndez (<leonardo.melendez@uabc.edu.mx>)

## Pro-Planeta API
El código está organizado en una biblioteca de clases donde cada clase está organizada junto a otras clases relacionadas por medio de sus paquetes.

### Constantes de velocidad
Las clases que implementan entidades con movimiento (Player, Camion) cuentan con constantes `SPEED `que se pueden modificar para controlar la velocidad con la que se desplaza el jugador o el camión, así, se puede manipular la dificultad del juego.

### - Paquetes - 

### resourceLoaders (AudioLoader/ImageLoader)
Se utiliza para cargar las imágenes y el audio de forma independiente a la ejecución del programa. Éstos recursos se utilizan dentro de la clase Main para dibujar el sprite correspondiente al objeto en pantalla y reproducir el audio del juego.

### controller (ControlInput, ControlSetup)
La clase "ControlInput" es la que se encarga de manejar las acciones que realiza el usuario, ya sea si usa algun boton tactil o presiona una flecha en el teclado, esta clase tiene una serie de booleanos que identifican el estado de cada uno de estos botones de forma sincronizada con su contraparte (teclado / pantalla tactil). 

