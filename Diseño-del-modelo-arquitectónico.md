# Diseño del Modelo Arquitectonico - Diagrama de clases UML

<img width="1079" height="910" alt="image" src="https://github.com/user-attachments/assets/5025c05d-1845-4010-bf40-7e8d53ca0c3b" />

***


# Atributos y Métodos Clave de Cada Clase
# Clase Partida
> La clase Partida representa una partida completa de Parchís y coordina todo el juego.

## Atributos principales:
* > idPartida: identifica de forma única la partida.
* > jugadores: lista de jugadores que participan.
* > tablero: tablero donde se mueven las fichas.
* > dado: dado que se lanza en cada turno.
* > reglas: conjunto de reglas que se aplican a la partida.
* > turnoActual: jugador al que le toca jugar en ese momento.
* > contadorSeis: cuenta cuántos seis seguidos se han sacado en el turno.

## Métodos principales:
* > iniciarPartida: comprueba que haya suficientes jugadores, prepara el tablero y asigna el primer turno.
* > cambiarTurno: pasa el turno al siguiente jugador y reinicia la cuenta de seises.
* > finalizarPartida: revisa cuántas fichas en meta tiene cada jugador y decide el ganador.
* > agregarJugador: añade un jugador nuevo mientras no se supere el máximo permitido.
* > buscarJugadorPorColor: localiza a un jugador a partir del color de sus fichas.
* > métodos para consultar el jugador en turno y la lista de jugadores.

# Clase Jugador
> La clase Jugador representa a cada participante de la partida.
## Atributos principales:
* > idJugador: identifica al jugador.
* > nombre: nombre con el que se muestra en el juego.
* > avatar: imagen o icono del jugador.
* > color: color que identifica sus fichas.
* > fichas: conjunto de fichas que pertenecen al jugador.
* > turno: indica si es su turno actual.

## Métodos principales:
* > seleccionarFicha: permite elegir una de sus fichas para moverla.
* > obtener fichas en casa y en juego: separa fichas que no han salido de las que ya están en el tablero.
* > obtener fichas disponibles: indica qué fichas se pueden mover según el valor del dado.
* > métodos para consultar y cambiar sus datos básicos (nombre, color, turno).

# Clase Ficha
La clase Ficha representa una pieza que se mueve por el tablero.
## Atributos principales:
* > idFicha: identifica de forma única a la ficha.
* > color: coincide con el color del jugador dueño.
* > posicion: indica dónde está la ficha (casa, recorrido o meta).
* > enCasa: indica si aún no ha salido al tablero.
* > enMeta: indica si ya ha llegado al final del recorrido.
* > jugadorId: referencia al jugador propietario.
* > Métodos principales:
* > mover: avanza la ficha por el tablero si está en juego.
* > regresarACasa: devuelve la ficha a su posición inicial cuando es capturada.
* > llegarMeta: marca la ficha como finalizada al llegar a la meta.
* > métodos para consultar y actualizar su estado y posición.

# Clase Dado
La clase Dado representa el dado usado en la partida.
## Atributos principales:
* > valor: almacena el último número obtenido al lanzar.
* > Métodos principales:
* > lanzar: genera un número del uno al seis.
* > obtener valor: devuelve el último resultado del dado.

# Clase Tablero
La clase Tablero representa el recorrido por el que se mueven las fichas.
## Atributos principales:
* > casillas: lista de todas las posiciones del tablero.
* > constantes internas que definen el tamaño y la zona de meta.
* > Métodos principales:
* > inicializarTablero: crea y configura todas las casillas (normales y seguras).
* > moverFicha: actualiza la posición de una ficha en el tablero y gestiona su llegada a meta.
* > obtener casilla: devuelve una casilla concreta del tablero.
* > métodos para consultar el conjunto de casillas.

# Clase ReglasJuego
La clase ReglasJuego contiene la lógica y restricciones del juego.
## Atributos principales:
* > nombre: nombre de la variante de reglas.
* > descripcion: explicación general de las reglas.
* > Métodos principales:
* > comprobar turno extra: revisa si se obtiene turno adicional al sacar un seis.
* > comprobar salida con cinco: decide si se puede sacar ficha de casa con el valor actual del dado.
* > controlar tres seises seguidos: aplica la penalización si corresponde.
* > comprobar llegada a meta: revisa si una ficha ha terminado su recorrido.
* > aplicar reglas: aplica la lógica de capturas, barreras y premios después de cada movimiento.

# Clase Casilla
La clase Casilla representa una posición del tablero.
## Atributos principales:
* > indice: número que identifica la casilla.
* > tipo: indica si la casilla es normal o segura.
* > fichas: fichas que están actualmente en esa casilla.
* > Métodos principales:
* > esSegura: indica si en esa casilla no se pueden capturar fichas.
* > agregarFicha y removerFicha: añaden o quitan fichas de la casilla.
* > obtener fichas: devuelve las fichas que ocupan la casilla.
* > verificarBarrera: comprueba si hay dos fichas del mismo color formando una barrera.
***


# Relaciones entre clases
## Jugador – Ficha:
> Cada jugador posee una lista de fichas (exactamente cuatro), todas de su color.
> Es una relación uno a muchos (un jugador tiene varias fichas).
> Es composición: las fichas se crean junto al jugador y no tienen sentido sin él.
## Ficha – Casilla:
> Cada ficha está colocada en una casilla del tablero, o en la “casa” cuando aún no ha salido.
> Es una asociación: la ficha puede cambiar de casilla durante la partida y las casillas existen aunque no haya fichas encima.

## Tablero – Casilla:
> El tablero está formado por un conjunto fijo de casillas que representan las posiciones del recorrido.
> Es una relación de uno a muchos (un tablero contiene muchas casillas).
> Es composición: las casillas solo existen como parte del tablero.

## Partida – Jugador, Dado, ReglasJuego, Tablero:
> La partida coordina todo el juego: jugadores, dado, reglas y tablero.
> Con los jugadores hay agregación: la partida tiene una lista de jugadores, pero estos podrían existir fuera de esta partida.
> Con el dado, las reglas y el tablero hay composición: se crean dentro de la partida y solo tienen sentido mientras la partida existe.
> La partida actúa como “centro de control” que organiza el flujo del juego.

## ReglasJuego – Ficha, Casilla, Jugador, Tablero:
> El objeto ReglasJuego utiliza fichas, casillas, jugadores y tablero para comprobar si los movimientos son válidos, aplicar castigos y premios, y decidir eventos como comer fichas o llegar a meta.
> Es una dependencia / asociación de uso: ReglasJuego necesita estas clases para funcionar, pero no es dueña de ellas ni controla su ciclo de vida.

***

> # Reglas de negocio implementadas
> ## Turno y Dado
> 1. Turno extra con 6: Sacar un 6 permite repetir turno sin cambiar jugador.
> 1. Tres 6 seguidos: Penalización: la última ficha movida vuelve a casa.
> 1. Jugadores: Mínimo 2, máximo 4. No se permite un quinto.
> 1. Movimiento y Fichas
> 1. Salida con 5: Fichas en casa solo salen con un 5; máximo una por turno.
> 1. Meta bloqueada: Fichas en meta no se mueven más.
> 1. Movimiento básico: Avanza según el dado; si supera el final, llega a meta.
> 1. Captura: En casilla no segura con rivales, los envía a casa y da premio extra.
> 1. Interacción en Tablero
> 1. Casillas seguras: No permiten capturas; protegen fichas.
> 1. Comer fichas: En casillas normales, envía rivales a casa y recompensa con turno extra.
> 1. Barreras: Dos fichas iguales en una casilla bloquean paso y captura rival.
> 1. Victoria y Estados
> 1. Estados de ficha: Casa (sale solo con 5) → Juego (móvil) → Meta (final, inmóvil).
> 1. Llegada a meta: Marca ficha finalizada; da premio menor.
> 1. Victoria: Primer jugador con todas sus fichas en meta gana la partida.



