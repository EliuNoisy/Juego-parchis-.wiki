# Diseño del Modelo Arquitectonico - Diagrama de clases UML

<img width="1026" height="858" alt="Captura de pantalla 2025-12-05 000709" src="https://github.com/user-attachments/assets/e893eed4-6e91-4666-afe3-0dfdff04c739" />


***


## Atributos y Métodos Clave de Cada Clase
#️⃣ Clase Partida

Representa una partida completa de Parchís y coordina todo el juego.

Atributos principales

idPartida: int – Identificador único de la partida

jugadores: List<Jugador> – Lista de jugadores participantes (2–4 jugadores)

tablero: Tablero – Tablero donde se desarrolla el juego

dado: Dado – Dado utilizado para generar movimientos

reglas: ReglasJuego – Conjunto de reglas aplicadas

turnoActual: Jugador – Jugador que tiene el turno actual

contadorSeis: int – Cuenta los seis consecutivos del turno actual

Métodos principales

Partida(id: int) – Constructor de la partida

iniciarPartida(): void – Verifica jugadores y asigna primer turno

cambiarTurno(): void – Avanza al siguiente jugador

setTurnoActual(jugadorId: int): void – Establece el turno manualmente

finalizarPartida(): void – Determina el ganador y cierra la partida

agregarJugador(jugador: Jugador): void – Agrega un jugador

buscarJugadorPorColor(color: String): Jugador – Retorna jugador por color

getTurnoActual(): Jugador – Obtiene el jugador actual

incrementarContadorSeis(): void – Incrementa conteo de seises

reiniciarContadorSeis(): void – Reinicia conteo de seises

#️⃣ Clase Jugador

Representa a cada participante.

Atributos principales

idJugador: int – ID único del jugador

nombre: String – Nombre del jugador

avatar: String – Imagen/ícono del jugador

color: String – Color (Amarillo, Azul, Rojo, Verde)

fichas: List<Ficha> – Sus 4 fichas

turno: boolean – Indica si es su turno

Métodos principales

Jugador(id: int, nombre: String, color: String) – Crea jugador con sus fichas

seleccionarFicha(indice: int): Ficha – Selecciona una ficha (0–3)

getFichasDisponibles(valorDado: int): List<Ficha> – Fichas movibles según dado

getFichasEnCasa(): List<Ficha> – Fichas no han salido

getFichasEnJuego(): List<Ficha> – Fichas en el tablero

getNombre(): String

getColor(): String

setTurno(turno: boolean): void

#️⃣ Clase Ficha

Representa una pieza que se mueve por el tablero.

Atributos principales

idFicha: int – ID único

color: String – Color

posicion: int – Posición (-1 casa, 0–67 tablero)

enCasa: boolean – No ha salido

enMeta: boolean – Ya llegó

jugadorId: int – ID del jugador dueño

Métodos principales

Ficha(color: String)

Ficha(color: String, jugadorId: int)

mover(pasos: int): void

regresarACasa(): void

llegarMeta(): void

getColor(): String

getPosicion(): int

setPosicion(posicion: int): void

isEnCasa(): boolean

isEnMeta(): boolean

#️⃣ Clase Tablero

Representa el recorrido del juego.

Atributos principales

casillas: List<Casilla>

TOTAL_CASILLAS: int = 68

CASILLA_META: int = 67

Métodos principales

Tablero() – Inicializa las casillas

moverFicha(ficha: Ficha, pasos: int): void

getCasilla(posicion: int): Casilla

getCasillas(): List<Casilla>

#️⃣ Clase Casilla

Una posición del recorrido.

Atributos principales

numeroCasilla: int

tipo: String – "normal" o "segura"

esSegura: boolean

fichas: List<Ficha>

Métodos principales

Casilla(numero: int, tipo: String)

agregarFicha(ficha: Ficha): void

removerFicha(ficha: Ficha): void

verificarBarrera(): boolean

getFichas(): List<Ficha>

esSegura(): boolean

#️⃣ Clase Dado

Genera valores aleatorios.

Atributos principales

valor: int

Métodos principales

Dado()

lanzar(): int

getValor(): int

#️⃣ Clase ReglasJuego

Contiene las reglas del juego.

Atributos principales

nombre: String

descripcion: String

Métodos principales

ReglasJuego()

verificarTurnoExtra(valorDado: int): boolean

verificarSacarFichaConCinco(valorDado: int): boolean

verificarTresSeisSeguidos(contadorSeis: int): boolean

verificarMeta(ficha: Ficha): boolean

aplicar(jugador: Jugador, ficha: Ficha, tablero: Tablero, partida: Partida): int

## Relaciones entre Clases
Partida – Jugador

Agregación (1 a 2..4)

Jugadores existen fuera de Partida

Partida – Tablero

Composición (1 a 1)

Partida – Dado

Composición (1 a 1)

Partida – ReglasJuego

Composición (1 a 1)

Partida – Jugador (turnoActual)

Asociación simple

Jugador – Ficha

Composición (1 a 4)

Tablero – Casilla

Composición (1 a 68)

Casilla – Ficha

Agregación (1 a N)

Tablero – Ficha

Dependencia

ReglasJuego – Ficha/Casilla/Jugador/Tablero/Partida

Dependencia

## Reglas de Negocio Implementadas
Salida de Casa con 5

Solo sale si dado = 5

Ficha pasa de casa a casilla de salida

No se puede mover si está en meta

Fichas en meta no se mueven

Validación de movimientos

Posición válida

No superar meta

Movimiento permitido según estado

Casillas seguras y barreras

Seguras: 5, 22, 39, 56…

Barreras: 2 fichas mismo color en misma casilla

Captura de rivales

Rival vuelve a casa

+20 casillas premio

Posible turno extra

Llegada a Meta

Al llegar al 67

+10 casillas premio

Turno extra

Al sacar 6

Al capturar ficha

Penalización por Tres 6 Seguidos

Ficha vuelve a casa

Se reinicia turno

Turno pasa al siguiente

Inicio y Fin de Partida

Inicio: mínimo 2 jugadores y sin colores repetidos

Fin: jugador con 4 fichas en meta gana

