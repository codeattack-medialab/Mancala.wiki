# Mancala (Bao de Zanzíbar)

## Diseño de pantallas

[[Images/scenes-prototype1.png]]

[Original en formato SVG](Images/scenes-prototype1.svg)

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
* Al seleccionar una casilla, aparecen dos flechas encima de la casilla elegida y se resalta la casilla donde terminaría la jugada en caso de ir en un sentido u otro y qué se captura. Se podrá elegir el sentido pulsando la flecha o las casillas adyacentes. (las flechas y casillas estarán en diferente color, rojo izquierda y azul derecha, por si juega alguien daltónico).
* Al caer en la casilla cuadrada, aparece un menú pequeño (no mucho más grande que el tamaño de la casilla), con las opciones posibles para dicha casilla (continuar plantando o parar, recordando que esta regla solo se aplica si en dicha casilla hay seis o más fichas).
* Fichas por colocar: aparecerán las propias fichas que quedan por poner, y un número que indica esta cantidad. Se podrá desactivar con la opción de "HUD minimalista", y activar con "HUD inmersivo". 
* Fichas en juego por jugador, indica en una barra el porcentaje de fichas en juego entre el jugador 1 (rojo) y la  IA /jugador 2. Se podrá desactivar con la opción de "HUD minimalista", y activar con "HUD inmersivo". 
* Aparecerán explícitamente las fichas del jugador no colocadas fuera del tablero, en su lado,y las de la máquina, al suyo.
* Panel que indica quien está jugando.
* Indicador de la fase de juego, la de siembra o la segunda.
* Un icono de menú de juego, accesible mediante escape o sucedáneo, mientras este menú esté abierto, el juego se pausa y no se pueden hacer movimientos.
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

### Opciones de juego

Estos cambios prevalecen al cerrar el juego.
* HUD inmersivo/minimalista: hace visible o no toda la información referente a las fichas fuera o dentro del tablero.
 
* Cambiar dificultad: modifica la IA para que sea más fácil o difícil. Esta opción no aparece en multijugador.

### Historia del mancala y el Bao
En una escena a parte se expone la información.

## Diseño de escenas
En esta sección se enumerarán todas las escenas de godot, así como los nodos que tendrá y la estructura que tendrá el código.
### Parser entre python y Godot
En la comunicación con python y Godot, Godot funcionará a  modo de interfaz humano - python, donde la persona hará un movimiento, este será codificado y enviado a pyhton. Python calculará todas las casillas recorridas y todos los movimientos que se han producido, y devolverá a godot la información para que muestre en el tablero lo sucedido. De este modo,  hay que definir qué información se envía y recibe.
Estructura de los datos que Godot envía a Python: una vez que el jugador pulse una tecla y decida hacia donde se mueve, se enviará un dato estructurado como :
* Movimiento.
* Jugador.
* (Hay que meter el resto).
Si el jugador es una IA, se enviará una señal que le diga a python que es él quien elige movimiento.

Por otra parte, Python devuelve un dato que puede ser, o bien una señal del movimiento ilegal, de modo que godot no hace nada, o una orden con la información de la jugada:
* Una lista con todas las casillas que se recorren. Godot recorrerá estas casillas dejando las semillas.
* Valor que diferencia entre terminar, combo, almacén, captura, captura y combo y jugador gana (se cumplen condiciones de victoria). Para realizar bien un combo bien otro movimiento, se ejecuta como si fuera una acción nueva con las restricciones que ofrece cada acción, eligiendo una casilla de los laterales o bien eligiendo la actual casilla si es un combo. Esta información se manda a Pyhton como si fuera un movimiento normal, codificado como antes mencionado.
