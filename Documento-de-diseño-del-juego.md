# Mancala (Bao de Zanzíbar)

## Diseño de pantallas

### Título

La primera pantalla será la pantalla de título, que tendrá los elementos básicos:
* Titulo
* Lista de opciones
  * Jugar contra IA: Si hay dificultad variable, antes del cambio de escena aparecerá una pequeña pantalla donde elegirla. Jugador inicial al azar.
  *Cargar partida/repetición: (en la pantalla de carga indicar si esa partida es multi o un jugador. Las repeticiones están en una columnda/separado explícitamente de las partidas guardadas.
  * Multijugador local: Será en la misma pantalla sin girar tablero: Ambos jugadores eligen nombre, y quien juega "abajo" y "arriba" del tablero se hace al azar. Jugador inicial al azar.
  * Tutorial : Explica al jugador las reglas del juego, se propone que se hagan dos tutoriales, uno básico y uno avanzado. Existe un enlace a un video de youtube creado por un tercero con un tutorial extenso por el cual podemos aprender bien las reglas: https://www.youtube.com/watch?v=ZPg_0Mb-BUU&feature=youtu.be.
  * Historia del mancala y el Bao: explicará de manera breve la historia y motivación del juego.
* Opciones: Esta opción se introducirá de necesitarse. Por ejemplo, podrá ajustarse ciertos colores del diseño o la dificultad la de IA.
* Salir
* RRSS: apartado donde iría el link a github, y rrss, en una esquina.

En la misma pantalla, si se coloca el cursor sobre las opciones, aparece al lado una
breve descripción de cada opción.

### Pantalla de carga

No es necesario pantalla de carga. 

### Juego contra IA:

Elementos de la pantalla (El cambio de turno se produce al terminar la animación del movimiento).

* Tablero.
* Al colocar una ficha, aparecen dos flechas encima de la casilla elegida. Al poner el ratón encima se resalta la casilla donde terminaría la jugada en caso de ir en un sentido u otro y qué se captura. Se podrá elegir el sentido pulsando la flecha o las casillas adyacentes.
* Al caer en la casilla cuadrada, aparece un menú pequeño (no mucho más grande que el tamaño de la casilla), con las opciones posibles para dicha casilla.
* Indicador de fichas en juego, fichas por colocar.
* Aparecerán explícitamente las fichas del jugador no colocadas fuera del tablero, en su lado,y las de la máquina, al suyo.
* ¿temporizador si hay tiempo?
* Panel que indica quien está jugando.
* Indicador de la fase de juego, la de siembra o la segunda.
* Un icono de opciones, accesible mediante escape o sucedáneo, mientras este menú esté abierto, el juego se pausa.
  * Reanudar.
  * Reiniciar.
  * Guardar partida/cargar (hay que hablar si introducir algo para que no se puedan retroceder pasos, como autoguardar al salir)
  * Volumen
  * Salir
* Transición entre primera y segunda fase: una simple animación avisando, lo más simple y rápido posible, por ejemplo, que cambie el marcador que indica fase con una animación y un leve sonido y ya.
* Fin de partida y ganador (un “Cartel” que aparece en pantalla y dice quien
ha ganado, posteriormente se abre otro menú en la misma pantalla).
* Pantalla de fin de partida: 
  *Repetir partida.
  *Guardar repetición.
  *Salir a menú.
(¿No sería muy difícil guardar la partida?).

### Tutorial

Habrá dos tutoriales, uno básico y otro más avanzado. Al iniciar el tutorial se podrá elegir entre el tutorial básico y el avanzado. Se abrirá en una escena aparte.
Se explicará el juego por pasos, en un inicio se explica de manera genérica el juego, luego los elemento de pantalla y a continuación las reglas. La explicación aparecerá en un cuadro de texto y el jugador ejecutará los movimientos. Podrá retroceder en cualquier momento por si necesita repetir algo.
Aparecerán los mismos elementos que en la partida normal, pero sin tiempo y los movimientos bloqueados a ciertas casillas, para controlar los movimientos que se harán en el tutorial.

### Multijugador local

Similar pero aparecen los nombres donde se indica quien está jugando. No se puede elegir el mismo nombre. Al guardar, también hay que guardar los nombres.

### Repetir partida

La partida se reproduce automáticamente. Se puede pausar, avanzar o retroceder pasos.

### Historia del mancala y el Bao
En una escena a parte se expone la información.