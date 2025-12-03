# Diagrama de componentes
***

<img width="1161" height="770" alt="image" src="https://github.com/user-attachments/assets/df049e03-ae1d-42ea-81fa-cfc4d710f4e7" />


> Este `diagrama de componentes `muestra la arquitectura general del juego de Parchís en modo P2P. En la parte de Vista se encuentran las pantallas de sala de espera y tablero, que interactúan con el Controlador de Partida. Este controlador utiliza el `Modelo (Partida, Jugador, Ficha, Tablero, Dado y ReglasJuego)` para aplicar la lógica del juego y, a su vez, se apoya en el Controlador de Red.` La capa de Red P2P, formada por P2PNetworkManager, DescubrimientoRed, Dispatcher, ConexionPeer y MensajeJuego,` se encarga de enviar y recibir los mensajes necesarios para sincronizar la partida entre los distintos jugadores.
***

# Diagrama de despliegue
***
<img width="1542" height="532" alt="image" src="https://github.com/user-attachments/assets/3e9cb552-2eaf-479f-a741-df9156b6b814" />

> `Ese diagrama de despliegue muestra cómo se ejecuta el juego de Parchís en dos nodos iguales (Nodo Jugador 1 y Nodo Jugador 2)` conectados por una red TCP/IP. En cada nodo, la Vista (pantallas de sala de espera y tablero) envía eventos de usuario al ControladorPartida, que aplica las operaciones de juego sobre las clases del modelo (Partida, ReglasJuego, Tablero, Jugador, Dado y Casilla/Ficha). Cuando hay que sincronizar la partida con otros jugadores, el ControladorPartida avisa al ControladorRed, que usa la capa P2P (P2PNetworkManager, ConexionPeer, DescubrimientoRed y Dispatcher) para enviar y enrutar MensajeJuego a través de la red, manteniendo ambos nodos coordinados.
***

