#  Proyecto: Parchís Star
Materia. Arquitectura de Software

## Integrantes del equipo y roles asumidos

_**Desarrolladores Backend**_
>Martin Eliu Ayon Osuna  252028
> > Jorge Omar Zazueta Huerta  252028
***

_**Desarrolladora Frontend**_
>Karol Guadalupe Lopez Navarro 252668
***

_**Arquitecta de Software**_
> Ashly Shantal Cota Pacheco  252028


_**Pruebas del Sistema (Tester)**_
>Cristopher Alejandro Reyes Yocupicio
***

## Enlace al repositorio del código
> Link: https://github.com/EliuNoisy/Juego-parchis-.git

***

## Descripción del proyecto.
Parchis Star es una versión digital y multijugador del clásico juego de mesa Parchís donde compites en línea con amigos u otros jugadores para llevar tus cuatro fichas desde la casa hasta la meta antes que los demás. Se juega tirando dados, sacando fichas de la base, avanzando por el tablero, comiendo fichas rivales y aprovechando casillas especiales como estrellas o seguros para ganar ventaja.

Parchís Star se estructura como una aplicación web con pantallas en HTML y lógica en JavaScript, basada en el flujo clásico de registro, selección de usuario, creación/unión a sala y tablero de juego. El usuario primero crea un perfil con nombre y avatar (guardado en localStorage), luego entra a la pantalla principal donde puede crear una sala (como anfitrión) o unirse usando un código (como invitado); ambos casos almacenan el código de sala y el rol en localStorage y redirigen a la sala de espera, que conecta con el servidor por WebSocket usando ese código y rol. Cuando están emparejados, SalaEspera redirige a Tablero.html donde se gestiona la partida y el movimiento de fichas mediante mensajes del servidor, permitiendo juego online sincronizado.
***


