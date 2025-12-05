# Diseño del Modelo Arquitectonico - Diagrama de clases UML

<img width="1026" height="858" alt="Captura de pantalla 2025-12-05 000709" src="https://github.com/user-attachments/assets/e893eed4-6e91-4666-afe3-0dfdff04c739" />


***


# Atributos y Métodos Clave de Cada Clase
## Clase Partida
### Representa una partida completa de Parchís y coordina todo el juego.
**### Atributos principales:**
***** idPartida:** int** - Identificador único de la partida
***** jugadores:** List<Jugador>** - Lista de jugadores participantes (2-4 jugadores)
***** tablero: **Tablero** - Tablero donde se desarrolla el juego
***** dado:** Dado** - Dado utilizado para generar movimientos
***** reglas:** ReglasJuego **- Conjunto de reglas aplicadas
***** turnoActual:** Jugador** - Jugador que tiene el turno actual
***** contadorSeis:** int** - Cuenta los 6 consecutivos del turno actual
**### Métodos principales:**
*** Partida(id: int) **- Constructor de la partida
* **iniciarPartida(): void** - Inicia la partida, verifica jugadores y asigna primer turno
*** cambiarTurno(): void** - Pasa el turno al siguiente jugador
*** setTurnoActual(jugadorId: int): void** - Establece manualmente el turno a un jugador
*** finalizarPartida(): void** - Finaliza la partida y determina el ganador
*** agregarJugador(jugador: Jugador): void** - Agrega un jugador a la partida
*** buscarJugadorPorColor(color: String): Jugador** - Busca un jugador por su color
*** getTurnoActual(): Jugador **- Obtiene el jugador en turno
***** incrementarContadorSeis(): void** - Incrementa el contador de 6 seguidos**
*** reiniciarContadorSeis(): void** - Reinicia el contador de 6 seguidos

Clase Jugador
Representa a cada participante de la partida.
Atributos principales:
•	idJugador: int - Identificador único del jugador
•	nombre: String - Nombre del jugador
•	avatar: String - Imagen o icono del jugador
•	color: String - Color que identifica sus fichas (Amarillo, Azul, Rojo, Verde)
•	fichas: List<Ficha> - Lista de 4 fichas del jugador
•	turno: boolean - Indica si es su turno actual
Métodos principales:
•	Jugador(id: int, nombre: String, color: String) - Constructor que crea jugador con 4 fichas
•	seleccionarFicha(indice: int): Ficha - Selecciona una ficha específica (0-3)
•	getFichasDisponibles(valorDado: int): List<Ficha> - Obtiene fichas que pueden moverse según el dado
•	getFichasEnCasa(): List<Ficha> - Obtiene fichas que no han salido
•	getFichasEnJuego(): List<Ficha> - Obtiene fichas en el tablero
•	getNombre(): String - Obtiene el nombre del jugador
•	getColor(): String - Obtiene el color del jugador
•	setTurno(turno: boolean): void - Establece si es su turno

Clase Ficha
Representa una pieza que se mueve por el tablero.
Atributos principales:
•	idFicha: int - Identificador único de la ficha
•	color: String - Color de la ficha (coincide con el del jugador)
•	posicion: int - Posición actual en el tablero (-1 = casa, 0-67 = tablero)
•	enCasa: boolean - Indica si está en casa (no ha salido)
•	enMeta: boolean - Indica si llegó a la meta (finalizada)
•	jugadorId: int - Referencia al jugador propietario
Métodos principales:
•	Ficha(color: String) - Constructor básico
•	Ficha(color: String, jugadorId: int) - Constructor con ID de jugador
•	mover(pasos: int): void - Mueve la ficha el número de pasos indicado
•	regresarACasa(): void - Devuelve la ficha a casa (cuando es comida)
•	llegarMeta(): void - Marca la ficha como finalizada
•	getColor(): String - Obtiene el color de la ficha
•	getPosicion(): int - Obtiene la posición actual
•	setPosicion(posicion: int): void - Establece la posición
•	isEnCasa(): boolean - Verifica si está en casa
•	isEnMeta(): boolean - Verifica si está en meta

Clase Tablero
Representa el recorrido por el que se mueven las fichas.
Atributos principales:
•	casillas: List<Casilla> - Lista de todas las casillas del tablero
•	TOTAL_CASILLAS: int = 68 - Número total de casillas
•	CASILLA_META: int = 67 - Posición de la meta
Métodos principales:
•	Tablero() - Constructor que inicializa las 68 casillas
•	moverFicha(ficha: Ficha, pasos: int): void - Mueve una ficha en el tablero
•	getCasilla(posicion: int): Casilla - Obtiene una casilla específica
•	getCasillas(): List<Casilla> - Obtiene todas las casillas

Clase Casilla
Representa una posición específica del tablero.
Atributos principales:
•	numeroCasilla: int - Número identificador de la casilla (0-67)
•	tipo: String - Tipo de casilla ("normal" o "segura")
•	esSegura: boolean - Indica si es una casilla segura
•	fichas: List<Ficha> - Fichas que están actualmente en la casilla
Métodos principales:
•	Casilla(numero: int, tipo: String) - Constructor de la casilla
•	agregarFicha(ficha: Ficha): void - Agrega una ficha a la casilla
•	removerFicha(ficha: Ficha): void - Remueve una ficha de la casilla
•	verificarBarrera(): boolean - Verifica si hay barrera (2 fichas del mismo color)
•	getFichas(): List<Ficha> - Obtiene las fichas en la casilla
•	esSegura(): boolean - Indica si la casilla es segura

Clase Dado
Representa el dado usado en la partida.
Atributos principales:
•	valor: int - Último valor obtenido al lanzar
Métodos principales:
•	Dado() - Constructor que inicializa el generador aleatorio
•	lanzar(): int - Genera un número aleatorio entre 1 y 6
•	getValor(): int - Obtiene el último valor lanzado

Clase ReglasJuego
Contiene la lógica y restricciones del juego.
Atributos principales:
•	nombre: String - Nombre de la variante de reglas
•	descripcion: String - Descripción de las reglas
Métodos principales:
•	ReglasJuego() - Constructor de las reglas
•	verificarTurnoExtra(valorDado: int): boolean - Verifica si obtiene turno extra (con 6)
•	verificarSacarFichaConCinco(valorDado: int): boolean - Verifica si puede sacar ficha (con 5)
•	verificarTresSeisSeguidos(contadorSeis: int): boolean - Verifica penalización por 3 seises
•	verificarMeta(ficha: Ficha): boolean - Verifica si la ficha llegó a meta
•	aplicar(jugador: Jugador, ficha: Ficha, tablero: Tablero, partida: Partida): int - Aplica todas las reglas después de un movimiento (capturas, barreras, premios)

Relaciones entre clases
Partida – Jugador
•	Agregación uno a muchos (1 a 2..4).
•	Partida administra a todos los jugadores registrados.
•	Los jugadores pueden existir independientemente de la partida.
Partida – Tablero
•	Composición uno a uno.
•	El tablero solo existe en el contexto de una partida.
•	Su ciclo de vida depende completamente de Partida.
Partida – Dado
•	Composición uno a uno.
•	El dado es parte integral de la partida para generar valores aleatorios en cada turno.
Partida – ReglasJuego
•	Composición uno a uno.
•	Define las reglas aplicables: validación de movimientos, penalizaciones y premios.
Partida – Jugador (turnoActual)
•	Asociación uno a uno (referencia temporal).
•	Mantiene referencia al jugador en turno, cambia mediante cambiarTurno().
Jugador – Ficha
•	Composición uno a muchos (1 a 4).
•	Cada jugador posee exactamente 4 fichas de su color.
•	Se gestionan mediante seleccionarFicha(), getFichasEnCasa(), getFichasEnJuego().
Tablero – Casilla
•	Composición uno a muchos (1 a 68).
•	Las 68 casillas representan el recorrido completo del juego.
•	Se gestionan mediante getCasilla() y getCasillas().
Casilla – Ficha
•	Agregación uno a muchos (1 a 0..*).
•	Una casilla puede contener cero o más fichas temporalmente.
•	Se gestionan mediante agregarFicha(), removerFicha() y verificarBarrera().
Tablero – Ficha
•	Uso/Dependencia.
•	Tablero ejecuta movimientos mediante moverFicha() y gestiona llegadas a meta.
ReglasJuego – Ficha, Casilla, Jugador, Tablero, Partida
•	Uso/Dependencia.
•	Aplica la lógica del juego: validaciones, capturas, barreras y premios.
•	No controla el ciclo de vida de estas clases, solo las consulta.








Reglas de negocio implementadas
Salida de Casa con 5
•	Una ficha en casa (enCasa == true) solo puede salir al tablero si el dado muestra 5.
•	Al salir, la ficha se coloca en la casilla de salida correspondiente a su color.
No se puede mover si está en meta
•	Si enMeta == true, la ficha no puede moverse más.
•	Los métodos de movimiento rechazan cualquier intento de mover fichas finalizadas.
Validación de movimientos
•	Antes de mover, se verifica: 
o	Que la nueva posición esté dentro del recorrido permitido (0-67).
o	Que el número de pasos no supere la casilla de meta.
o	Que el movimiento sea compatible con el estado actual de la ficha.
Casillas seguras y barreras
•	Casillas seguras: Posiciones 5, 22, 39, 56 y cada 17 casillas donde no se puede capturar.
•	Barreras: Dos fichas del mismo color en una casilla bloquean el paso a rivales y protegen contra capturas.
•	verificarBarrera() detecta si hay barrera en una casilla.
Captura de rivales
•	Al caer en casilla ocupada por rival solitario en casilla normal: 
o	La ficha rival regresa a casa mediante regresarACasa().
o	Se otorgan +20 casillas de premio al jugador que capturó.
o	La captura se registra y puede conceder turno extra.
Llegada a meta
•	Si el movimiento alcanza o supera la casilla 67, la ficha llega a meta.
•	Al llegar a meta se otorgan +10 casillas de premio.
•	verificarMeta() valida si la ficha ha completado su recorrido.
Turno extra
•	Se otorga turno extra en situaciones especiales: 
o	Al sacar 6 en el dado (verificarTurnoExtra()).
o	Al capturar una ficha rival.
•	La partida decide si el turno pasa al siguiente jugador o se repite.
Penalización: Tres 6 seguidos
•	Si un jugador saca tres 6 consecutivos (verificarTresSeisSeguidos()): 
o	La última ficha movida regresa a casa.
o	El contador se reinicia y el turno pasa al siguiente jugador.
Inicio y fin de partida
•	Inicio: iniciarPartida() verifica: 
o	Que haya mínimo 2 jugadores registrados.
o	Que no haya colores repetidos.
o	Asigna el primer turno.
•	Fin: finalizarPartida() termina cuando: 
o	Un jugador coloca sus 4 fichas en meta (victoria).
o	Se genera evento de fin de partida con el resultado.


