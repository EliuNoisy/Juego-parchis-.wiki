# Patron MVC
## Diagrama UML simple (clases: Modelo, Vista, Controlador).

> <img width="681" height="550" alt="image" src="https://github.com/user-attachments/assets/23cf7a5c-de9e-4d68-886a-d31166f4f230" />
***
### Explicación de: ¿Qué clase(s) pertenecen al Modelo?   
> En el patrón MVC, el Modelo es la parte que gestiona los datos y la lógica del juego. En este, el Modelo reúne las clases que representan el estado interno de la partida y las reglas del parchís. Estas clases se encargan de manejar jugadores, fichas, tablero, casillas, dado y las normas de movimiento, sin intervenir en cómo se muestran esos datos en pantalla.
### Clases del Modelo:
> 1. Partida
> 1. Jugador
> 1. Ficha
> 1. ReglasJuego
> 1. Tablero
> 1. Casilla
> 1. Dado


### ¿Por qué pertenecen al Modelo?
> Estas clases pertenecen al Modelo porque contienen toda la lógica del parchís: controlan turnos, movimientos, aplicación de reglas y el estado interno del tablero y de los jugadores. Su función es procesar, calcular y almacenar los datos necesarios para que la partida funcione correctamente, mientras que la Vista se limita a mostrar esa información al usuario.
### ¿Qué clase(s) pertenecen a la Vista?   
> En el patrón MVC, la Vista es la parte que se encarga de mostrar la información al usuario y de ofrecer las pantallas con las que interactúa. En mi proyecto de Parchís, la Vista está formada por las páginas web que presentan el tablero, los formularios y las distintas pantallas de navegación. Estas pantallas solo representan visualmente los datos que reciben del Modelo y del Controlador, sin implementar lógica de juego ni reglas internas.
### Pantallas de la Vista:
> * Principal.html
> * Registro.html
> * SeleccionUsuario.html
> * Tablero.html
> * ComenzandoPartida.html
> * SalaEspera.html
> * Pantalladecarga.html

### ¿Por qué pertenecen a la Vista?
> Estas pantallas pertenecen a la Vista porque su función es mostrar la información al usuario y permitir la interacción mediante botones, formularios y elementos gráficos. No gestionan turnos, movimientos ni reglas del parchís; simplemente presentan los datos que les proporciona el Modelo a través del Controlador y actualizan la interfaz cuando cambia el estado del juego.

### ¿Qué clase(s) pertenecen al Controlador? (ej: ControladorJuego) 
> En el patrón MVC, el Controlador es la parte que se encarga de recibir las acciones del usuario desde la Vista y traducirlas en operaciones sobre el Modelo. En mi proyecto de Parchís, el Controlador coordina la comunicación entre las pantallas de la aplicación y la lógica del juego: interpreta los eventos (por ejemplo, empezar partida, lanzar dado o mover ficha), actualiza el Modelo cuando hace falta y decide qué información debe mostrarse después en la Vista.

### Clases del Controlador:
> ControladorPartida
> ControladorRed

### ¿Por qué pertenecen al Controlador?
> Estas clases forman parte del Controlador porque son las responsables de gestionar las interacciones del usuario y el flujo de la aplicación. Se encargan de procesar las acciones que llegan desde la Vista, utilizar el Modelo para consultar o modificar el estado de la partida y determinar qué cambios deben reflejarse en la interfaz. Su papel principal es coordinar cómo se comunican la Vista y el Modelo, sin encargarse de almacenar todo el estado del juego ni de presentar directamente la información al usuario.

### Justificación: ¿Cómo ayuda MVC a mantener bajo acoplamiento?
> MVC ayuda a mantener bajo acoplamiento porque separa la aplicación en tres partes con trabajos distintos: el Modelo guarda los datos y la lógica del juego, la Vista solo muestra la información al usuario y el Controlador se encarga de conectar ambas cosas. Así, cada parte se centra en su tarea y no depende tanto de los detalles internos de las otras.

> Se pueden cambiar o mejorar cosas en una capa sin romper las demás. Por ejemplo, puedes modificar cómo se ve una pantalla sin tocar la lógica de la partida, o cambiar reglas del juego sin tener que reescribir las vistas.

