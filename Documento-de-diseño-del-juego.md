# Mancala (Bao de Zanzíbar)

## Diseño de pantallas

### Título

La primera pantalla será la pantalla de título, que tendrá los elementos básicos:
* Titulo
* Lista de opciones
  * Jugar contra IA: Si hay dificultad variable, antes de la transición aparecerá una pequeña pantalla donde elegirla. Jugador inicial al azar.
  * Multijugador local: Será en la misma pantalla sin girar tablero: Ambos jugadores eligen nombre, y quien juega "abajo" y "arriba" del tablero se hace al azar. Jugador inicial al azar.
  * Tutorial : Explica al jugador las reglas del juego, se propone que se hagan dos tutoriales, uno básico y uno avanzado. Existe un enlace a un video de youtube creado por un tercero con un tutorial extenso por el cual podemos aprender bien las reglas: https://www.youtube.com/watch?v=3V8d60Dq3CA.
  * Historia del mancala y el Bao: explicará de manera breve la historia y motivación del juego.
* Opciones: Esta opción se introducirá de necesitarse. Por ejemplo, podrá ajustarse ciertos colores del diseño o la dificultad la de IA.
* Salir
* RRSS: apartado donde iría el link a github, y rrss, en una esquina.

En la misma pantalla, si se coloca el cursor sobre las opciones, aparece al lado una
breve descripción de cada opción.

### Tutorial

Pantalla pendiente de definir.

### Pantalla de carga

Todas las transiciones que lo requieran tendrán pantalla de carga, podríamos poner algunas curiosidades del apartado historia.

### Juego contra IA

Elementos de la pantalla (El cambio de turno se produce al terminar la animación del movimiento).

* Tablero
* Indicador de fichas en juego, fichas por colocar.
* Aparecerán explícitamente las fichas del jugador no colocadas fuera del tablero, en su lado,y las de la máquina, al suyo.
* ¿temporizador si hay tiempo?
* Panel que indica quien está jugando.
* Indicador de la fase de juego, la de siembra o la segunda.
* Un icono de opciones, accesible mediante escape o sucedáneo, mientras este menú esté abierto, el juego se pausa.
  * Reanudar.
  * Reiniciar.
  * Guardar (Esto hay que hablarlo)
  * Volumen
  * Salir
* Transición entre primera y segunda fase: una simple animación avisando, lo más simple y rápido posible, por ejemplo, que cambie el marcador que indica fase con una animación y un leve sonido y ya.
* Fin de partida y ganador (un “Cartel” que aparece en pantalla y dice quien
ha ganado, posteriormente se abre otro menú en la misma pantalla).
* Pantalla de fin de partida: Repetir partida y salir a menú como opciones
(¿No sería muy difícil guardar la partida?)

### Multijugador local

Similar pero aparecen los nombres donde se indica quien está jugando. No se puede elegir el mismo nombre.
