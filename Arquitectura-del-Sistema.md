# Diagrama de componentes
***

<img width="1161" height="770" alt="image" src="https://github.com/user-attachments/assets/df049e03-ae1d-42ea-81fa-cfc4d710f4e7" />


> Este `diagrama de componentes `muestra la arquitectura general del juego de Parchís en modo P2P. En la parte de Vista se encuentran las pantallas de sala de espera y tablero, que interactúan con el Controlador de Partida. Este controlador utiliza el `Modelo (Partida, Jugador, Ficha, Tablero, Dado y ReglasJuego)` para aplicar la lógica del juego y, a su vez, se apoya en el Controlador de Red.` La capa de Red P2P, formada por P2PNetworkManager, DescubrimientoRed, Dispatcher, ConexionPeer y MensajeJuego,` se encarga de enviar y recibir los mensajes necesarios para sincronizar la partida entre los distintos jugadores.
***

# Diagrama de despliegue
***
<img width="769" height="911" alt="image" src="https://github.com/user-attachments/assets/d769ef49-f370-4fce-a579-51443d6838fd" />

> `Ese diagrama de despliegue muestra cómo se ejecuta el juego de Parchís en dos nodos iguales (Nodo Jugador 1 y Nodo Jugador 2)` conectados por una red TCP/IP. En cada nodo, la Vista (pantallas de sala de espera y tablero) envía eventos de usuario al ControladorPartida, que aplica las operaciones de juego sobre las clases del modelo (Partida, ReglasJuego, Tablero, Jugador, Dado y Casilla/Ficha). Cuando hay que sincronizar la partida con otros jugadores, el ControladorPartida avisa al ControladorRed, que usa la capa P2P (P2PNetworkManager, ConexionPeer, DescubrimientoRed y Dispatcher) para enviar y enrutar MensajeJuego a través de la red, manteniendo ambos nodos coordinados.
***

# Descripción del estilo arquitectónico asignado
***


> Se utiliza el estilo arquitectónico Peer to Peer (P2P), en el que el sistema se construye como una red de nodos con el mismo nivel de responsabilidad, en lugar de depender de un servidor central. En este enfoque, cada nodo puede solicitar y ofrecer servicios al resto, compartiendo directamente información y recursos con otros participantes de la red. Esto permite distribuir la carga de trabajo, evitar puntos únicos de fallo y facilitar que el sistema crezca de forma más flexible y escalable a medida que se incorporan nuevos nodos.

<img width="1246" height="701" alt="image" src="https://github.com/user-attachments/assets/d526aaa7-be76-4796-88da-300aaf2961d2" />

> Este diagrama muestra una arquitectura Peer to Peer con varios jugadores (Jugador 1, 2, 3 y 4), donde cada uno es un “peer” independiente. Dentro de cada jugador hay tres partes: una Interfaz de Usuario (tablero y fichas), un Motor del Juego (reglas y turnos) y un Módulo de Comunicación P2P (conexiones entre peers). No existe un servidor central: los módulos P2P de cada jugador se conectan entre sí para intercambiar información. Cada jugador mantiene su propia copia sincronizada del tablero y la red P2P transmite movimientos de fichas, turnos, eventos del dado y estado del tablero.fichas en meta gana la partida.

> # Explicación del estilo arquitectónico asignado y cómo se aplica al proyecto

> `El estilo arquitectónico Peer to Peer` organiza el sistema como una red de nodos que tienen el mismo rol y nivel de responsabilidad,` sin un servidor central que controle todo.` Cada nodo puede enviar y recibir peticiones, compartir datos y colaborar con los demás de forma directa a través de la red. Esto permite repartir la carga de trabajo, aumentar la tolerancia a fallos y facilitar que el sistema crezca, ya que al sumar nuevos nodos también se suman recursos y capacidad de procesamiento.

## ¿Cómo se aplica?
> En el juego de Parchís, este estilo se aplica haciendo que cada jugador ejecute una instancia completa del juego: `cada nodo tiene su propia lógica de partida y su propia interfaz.` A través de la capa de comunicación P2P, los nodos se conectan entre sí y se envían mensajes con las acciones importantes (tiradas de dado, movimientos de fichas, cambios de turno, etc.). Cada vez que un nodo recibe un mensaje, actualiza su copia local del tablero, de manera que todos mantienen el mismo estado sin necesidad de un servidor central. Así, todos los jugadores actúan como iguales en la red y la coordinación de la partida se consigue mediante el intercambio de mensajes entre peers.

# Componentes principales y sus responsabilidades

| Componente          | Responsabilidad                                                                 | Tecnología usada          |
|---------------------|----------------------------------------------------------------------------------|----------------------------|
| Nodo de juego       | Ejecuta una instancia completa del juego Parchís por jugador                     | Java + Navegador Web      |
| ControladorPartida  | Coordina la lógica del juego entre pantallas y modelo                            | Java                       |
| Modelo del juego    | Gestiona reglas, jugadores, tablero, fichas y dados                              | Java                       |
| PantallaSalaEspera  | Muestra la sala de espera y permite unirse o crear partida                       | HTML, CSS, JavaScript      |
| PantallaTablero     | Muestra el tablero y permite realizar las jugadas                                 | HTML, CSS, JavaScript      |
| ControladorRed      | Traduce las acciones del juego en mensajes P2P                                   | Java                       |
| P2PNetworkManager   | Gestiona las conexiones entre jugadores en la red P2P                            | Java Sockets               |
| ConexionPeer        | Maneja la comunicación directa con otros nodos (peers)                           | Java Sockets               |
| DescubrimientoRed   | Localiza y descubre otros jugadores disponibles en la red                        | Java                       |
| Dispatcher          | Enruta los mensajes recibidos al manejador correspondiente                      | Java                       |
| MensajeJuego        | Estructura de datos para los eventos de juego enviados por red                   | Java + JSON/Gson           |

