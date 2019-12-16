## Pro-Planeta API
El código está organizado en una biblioteca de clases donde cada clase está organizada junto a otras clases relacionadas por medio de sus paquetes.

### Constantes de velocidad
Las clases que implementan entidades con movimiento (Player, Camion) cuentan con constantes `SPEED `que se pueden modificar para controlar la velocidad con la que se desplaza el jugador o el camión, así, se puede manipular la dificultad del juego.

### - Paquetes - 

### resourceLoaders (AudioLoader/ImageLoader)
Se utiliza para cargar las imágenes y el audio de forma independiente a la ejecución del programa. Éstos recursos se utilizan dentro de la clase Main para dibujar el sprite correspondiente al objeto en pantalla y reproducir el audio del juego.

### controller (ControlInput, ControlSetup)
La clase **ControlInput** es la que se encarga de manejar las entradas de los controles. En esta clase estática se tienen 2 ArrayList que contiene cada uno el estado de una tecla/botón (presionado o no) y el KeyCode(JavaFX) con el que se identifica (Left, Up, A, B, etc.). Para registrar una tecla y que esta clase la "escuche" se utiliza el metodo "addButton(String)", siendo el parametro String un nombre valido de una KeyCode existente. La clase ControlInput solo mantiene variables booleanas para teclas registradas, por lo que se deben indicar las teclas a escuchar antes de poder utilizar los metodos de control como "isButtonPressed" o "setButtonPressed". **ControlSetup** inicializa de forma estatica los listeners para las botones asi como para el teclado.

### teclado (TecladoFX)
La clase abstracta **TecladoFX** inicializa 2 KeyEventHandler (keyPressHandler y keyReleaseHandler) los cuales unicamente llaman a funciones abstractas "actionOnPress" y "actionOnRelease" especificamente. Estas funciones deben ser sobre escritas por el programador al momento de instanciar un objeto para indicar la funcionalidad que desea que se realice cuando cualquier tecla sea presionada o liberada. Los KeyEventHandlers se agregan a una Scene por medio del método "setKeyboardOnScene(Scene)".