# Patron MVC
## Diagrama UML simple (clases: Modelo, Vista, Controlador).

> <img width="681" height="550" alt="image" src="https://github.com/user-attachments/assets/23cf7a5c-de9e-4d68-886a-d31166f4f230" />
***
### Explicación de: ¿Qué clase(s) pertenecen al Modelo?   
> En el patrón MVC, el Modelo es la parte que `gestiona los datos y la lógica del juego`. En este, el Modelo reúne las clases que representan el `estado interno` de la partida y `las reglas del parchís`.` Estas clases se encargan de manejar` jugadores, fichas, tablero, casillas, dado y las normas de movimiento, sin intervenir en cómo se muestran esos datos en pantalla.

### Clases del Modelo:
> 1. Partida
> 1. Jugador
> 1. Ficha
> 1. ReglasJuego
> 1. Tablero
> 1. Casilla
> 1. Dado


### ¿Por qué pertenecen al Modelo?
> Estas clases pertenecen al Modelo porque` contienen toda la lógica del parchís`: controlan turnos, movimientos, aplicación de reglas y el estado interno del tablero y de los jugadores. Su función es procesar, calcular y almacenar los datos necesarios para que la partida funcione correctamente, mientras que la Vista se limita a mostrar esa información al usuario.

### ¿Qué clase(s) pertenecen a la Vista?   
> En el patrón MVC, la Vista es la parte que se encarga de `mostrar la información al usuario y de ofrecer las pantallas con las que interactúa.` En mi proyecto de Parchís, la Vista está formada por las páginas web que presentan el tablero, los formularios y las distintas pantallas de navegación. Estas pantallas solo representan visualmente los datos que reciben del Modelo y del Controlador, sin implementar lógica de juego ni reglas internas.

### Clases de la Vista (Pantallas):
> * Principal.html
> * Registro.html
> * SeleccionUsuario.html
> * Tablero.html
> * ComenzandoPartida.html
> * SalaEspera.html
> * Pantalladecarga.html

### ¿Por qué pertenecen a la Vista?
> Estas pantallas pertenecen a la Vista porque su función es mostrar la información al usuario y` permitir la interacción mediante botones, formularios y elementos gráficos`. No gestionan turnos, movimientos ni reglas del parchís; simplemente presentan los datos que les proporciona el Modelo a través del Controlador y actualizan la interfaz cuando cambia el estado del juego.

### ¿Qué clase(s) pertenecen al Controlador? (ej: ControladorJuego) 
> En el patrón MVC, el Controlador es la parte que se encarga de recibir las acciones del usuario desde la Vista y traducirlas en operaciones sobre el Modelo. En mi proyecto de Parchís, el Controlador coordina la comunicación entre las pantallas de la aplicación y la lógica del juego: interpreta los eventos (por ejemplo, empezar partida, lanzar dado o mover ficha), actualiza el Modelo cuando hace falta y decide qué información debe mostrarse después en la Vista.

### Clases del Controlador:
> ControladorPartida
> ControladorRed

### ¿Por qué pertenecen al Controlador?
> `Estas clases forman parte del Controlador porque son las responsables de gestionar las interacciones del usuario y el flujo de la aplicación.` Se encargan de procesar las acciones que llegan desde la Vista, utilizar el Modelo para consultar o modificar el estado de la partida y determinar qué cambios deben reflejarse en la interfaz. Su papel principal es coordinar cómo se comunican la Vista y el Modelo, sin encargarse de almacenar todo el estado del juego ni de presentar directamente la información al usuario.

### Justificación: ¿Cómo ayuda MVC a mantener bajo acoplamiento?
> `MVC ayuda a mantener bajo acoplamiento porque separa la aplicación en tres partes con trabajos distintos:` el Modelo guarda los datos y la lógica del juego, la Vista solo muestra la información al usuario y el Controlador se encarga de conectar ambas cosas. Así, cada parte se centra en su tarea y no depende tanto de los detalles internos de las otras.

> Se pueden cambiar o mejorar cosas en una capa sin romper las demás. Por ejemplo, puedes modificar cómo se ve una pantalla sin tocar la lógica de la partida, o cambiar reglas del juego sin tener que reescribir las vistas.
***
# Patrón Dispatcher
> <img width="1638" height="513" alt="image" src="https://github.com/user-attachments/assets/7423e29b-a84a-498c-b0be-7c4d1c048754" />


## Diagrama de secuencia o flujo
El diagrama representa que cuando el jugador hace una acción en la pantalla, esa acción se envía al controlador de la partida, que construye un mensaje genérico con el tipo de evento y los datos y lo manda a través del `controlador de red` y `la red P2P` hasta el otro nodo; allí el controlador de red pasa el mensaje al dispatcher, el dispatcher se lo entrega al manejador de mensajes, el manejador actualiza el estado de la partida y, por último, el controlador de la partida hace que la pantalla se actualice para que el jugador vea el cambio.

***

### Descripción del componente Dispatcher o FrontController.
`El Dispatcher o FrontController` es un único componente que recibe todas las peticiones y las redirige al manejador correcto. Centraliza la lógica común (seguridad, validaciones, etc.) y, según el tipo de petición, llama al controlador o manejador específico que ejecuta la acción y genera la respuesta.
***


### En nuestro proyecto:
En el proyecto Parchís, el` Dispatcher` es el componente que recibe todos los MensajeJuego que llegan desde la red y los redirige al manejador adecuado según su tipo de evento. Centraliza la entrada de mensajes en un único punto, aplica la lógica común necesaria (como validaciones básicas) y luego invoca al `ManejadorMensaje correspondiente`, que se encarga de actualizar la partida y provocar la actualización del tablero.
***



### Ejemplo de uso:` "Cuando un jugador hace clic en Lanzar Dado….”`
> 1. El jugador hace clic en “Lanzar Dado” en la PantallaTablero.
> 1. La PantallaTablero le solicita al ControladorPartida que procese la acción.
> 1. El ControladorPartida genera un MensajeJuego de tipo “TIRAR_DADO” con los datos necesarios y lo envía al ControladorRed.
> 1. El ControladorRed manda el mensaje a través de la red P2P.
> 1. Al recibirlo, el ControladorRed del otro nodo lo pasa al Dispatcher.
> 1. El Dispatcher detecta el tipo “TIRAR_DADO” y lo redirige al ManejadorMensaje adecuado.
> 1. El ManejadorMensaje ejecuta la lógica para tirar el dado, actualiza el estado de la partida y solicita al ControladorPartida que actualice el tablero para todos los jugadores.

## Beneficios: En términos de Centralización, Seguridad, Trazabilidad.
1. ### Centralización:
> Todo mensaje de juego entra por un único punto (Dispatcher), lo que simplifica la gestión, evita duplicar lógica y facilita mantener y cambiar el flujo del sistema.
1. ### Seguridad:
> Al pasar todos los mensajes por el Dispatcher, se pueden aplicar validaciones y controles antes de que afecten al juego, reduciendo errores y usos indebidos.
1. ### Trazabilidad:
> Como todos los mensajes pasan por el mismo componente, es fácil registrar quién hizo qué y cuándo, ayudando a depurar fallos.

