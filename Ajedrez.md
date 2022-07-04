Welcome to the twE100_2122-bigmamadata wiki!

1. Tutorial de juego:

Después de seleccionar los nombres y asignar los colores de las piezas comienza el juego. Para mover pieza hay que escribir el numero de la fila y luego la colubna, seleccionando una casilla y luego se escribe la posición final,(EJ: " 6.1 a 5.1") hay que escribirlo de esa forma precisa para que el programa lo lea. A partir de aquí se jugaría de forma normal. Si se desea tomar un descanso o realizar una pausa basta con introducir "10".



***



2. FUNCIONES:

Nuestro código consta de un gran numero de funciones con complejas funcionalidades, aquí se explica una a una su propósito.


**void printcargarpartida();**

Esta función imprime un menú desde el que se podrá cargar la partida guardada previamente.


**void printinstruc();**

Con esta función aprenderemos a jugar al ajedrez mediante una pequeña guía y nos enseñará algunas curiosidades.


**void interfazjugcol();**

Con esta función conseguiremos leer el nombre del jugador que ha introducido el usuario y que previamente había sido grabado en un fichero.


**void creafichero1(char n[]);**

Con esta función conseguiremos leer el nombre del jugador que ha introducido el usuario.


**void creacolor1(char color1[]);**

Esta función nos permite escribir sobre un fichero el color de las fichas que ha elegido el usuario o que ha elegido el juego de forma aletoria.


**void ficheroColorUp();**

En función del color elegido por los jugadores, en la interfaz del juego se decidió colocar en cada una de la zona de las fichas el color a las que pertenece. Con esta función conseguimos especificar el color de las fichas del jugador 2 situado siempre en la parte posterior.


**void ficheroColorDown();**

En función del color elegido por los jugadores, en la interfaz del juego se decidió colocar en cada una de la zona de las fichas el color a las que pertenece. Con esta función conseguimos especificar en un fichero el color de las fichas del jugador 1 situado siempre en la parte inferior.


**void interfazparcolUp();**

Esta función nos permite leer el fichero creado en la función "void ficheroColorUp()" para situar el color del jugador 2 en la partida.


**void interfazparcolDown();**

Esta función nos permite leer el fichero creado en la función "void ficheroColorDown()" para situar el color del jugador 2 en la partida.


**void menupausa();**

Esta función imprime el menú de pausa que se puede utilizar en plena partida entre dos jugadores dándote la opción entre reanudar, guardar la partida, salir al menu principal o abandonar el juego.


**void menuPrincipal();**

Esta función nos imprime en pantalla el menú principal del juego desde el que podemos acceder a una partida rápida nueva, cargar una partida, iniciar un modo torneo, saber más sobre el ajedrez y como jugar o abandonar el juego.


**void cambio (char palabra[], int n);**
Esta función nos permite eliminar los salto de línea automáticos que se crean cuando utilizamos string ("%s").


**void printnuevapartida();**
Esta función nos imprime por pantalla el menú de nueva partida donde el jugador podrá introducir su nombre y seleccionar el color de fichas que desee o dejar que el juego lo haga por él mismo.


**void portadachess();**
Esta función hace una lectura de caracteres de un fichero en el que colocamos el título de "Chess" para darle un mejor aspecto a la interfaz del menú principal.


**void ganador();**
Esta función hace una lectura de caracteres de un fichero en el que colocamos el título del jugador de la partida y que aparecerá al finalizar la misma tras una victoria con la idea de dar un mejor aspecto a la interfaz de juego.


**int victoria();**

Esta función nos da un valor numérico del ganador de la partida. En el caso de jugador 1, nos devuelve un 1, y en el caso del jugador 2, nos devuele un 2. Con ello conseguimos imprimir por pantalla la victoria del jugador pertinente mediante la función "void ganador()".


**void seleccion();**

Esta función nos permite escribir sobre un fichero el color de las fichas que ha elegido el usuario o que ha elegido el juego de forma aletoria correspondido con un número. En el caso de las negras será el número 1 y en el e las blancas será el 2.


**int obtencion();**

Esta función hace una lectura del fichero creado por la función anterior y que lo utilizaremos para darle valor a una variable.


**void reanudarpartida();**
Con esta función conseguimos escribir en un fichero que jugador ha sido el que ha seleccionado el menú de pausa cuando estaba en la partida.


**int obtencionreanudarpartida();**
Con esta función conseguimos leer el fichero creado en la función anterior para saber que jugador había pulsado el menú de pausa en la partida de juego. Este valor se lo daremos a una variable.


**void reanudarpartida0();**

Esta función sitúa escribe un 0 en el fichero anterior una vez superado ciertas condiciones en el desarrollo de la partida entre los dos jugadores.


**int buscarNumero(int numero, int vector[], int n);**
Esta función nos ayudará a la creación de un conjunto de números indicando su longitud mediante un vector. Con ella, la creación de los números es aleatoria y sin repetición.


**void printtorneo();**
Esta función imprime el menú torneo donde podremos realizar un sistema de emparejamientos aleatorio entre 4 u 8 jugadores. Indicando las correspondientes semifinales (en el caso de 4 jugadores) o cuartos de final (en el caso de 8 jugadores).


**void MovimientoPiezas();**

Esta función imprime el menú donde se puede aprender como realiza sus movimientos cada una de las piezas del tablero.


**void Reglasespeciales();**

Esta función imprime el menú donde se puede aprender ciertas reglas especiales que comprende el ajedrez.

**void Comoganar();**

Esta función imprime el menú donde se puede aprender las distintas formas de poder alzarte con la victoria en el ajedrez.


**void mueve();**
Esta función controla los movimientos del jugador 1.


**void delay(double sec);**

Esta función nos ralentiza el proceso entre dos sucesos en función de los segundos seleccionados.


**void mainchess();**

Esta función es la principal para el juego del ajedrez, todas las funciones que trabajan para el funcionamiento del juego serán ejecutadas en esta. Donde se imprime la tabla, se organizan los turnos y se compraba el estado de la partida.


**void tabla();**

Esta función es la más simple y la más importante al mismo tiempo.
Su propósito es imprimir la tabla con los movimientos actualizados en cada turno, desgraciadamente hay un pequeño glitch que mueve todas las piezas del tablero y las junta, creando una tabla un poco mas confusa pero todavía perfectamente funcional.

**void guardar();**

Esta función nos permite guardar en un fichero la partida empezada entre dos de los jugadores.


**void cargar();**

Esta función nos permite carga el fichero anteriormente guardado de la partida empezada entre dos de los jugadores.


**void cargarnuevo();**

Esta función contiene en un fichero una partida nueva la cual se cargará una vez un jugador haya seleccionado en el menú de pausa ir al menú principal y se decida a iniciar una nueva partida. 


**int mov_valido2(struct COORDENADAS Curr,struct COORDENADAS New);**

Para saber que movimientos son balidos vamos ha recurrir a un sistema de parámetros que incluyan numerosos "if else if" para restringir el movimiento de cada pieza, si en se detecta cualquier caso distinto al valido se devolverá un 1 que para nuestro programa significara que no es posible ese movimiento y, por lo tanto, no quedara guardado, si es valido se devolverá un 0.


**int mov_valido(struct COORDENADAS Curr,struct COORDENADAS New)**

Detección de los limites de movimiento de las piezas, por ejemplo si el rey esta en jake o en jakemate.


**int b_total_mov_validos()**

Una simple función para contar el numero de movimientos validos totales de cualquier pieza blanca, hay otra función que hace lo mismo para las negras.


**int rn_enjake2(struct COORDENADAS Curr)**

Esta función nos va ha detectar como todas las piezas podrían poner en jake al rey. Para esto vamos ha usar una estrategia similar de 0 y 1 como en los movimientos. Básicamente para cada pieza vamos ha trazar un camino de coordenadas y si el rey no se encuentra en es camino se devolverá un uno ,en cuanto el rey este en jake se devolverá un 0, asi sabremos que estamos en jake. Y esta función será crucial para saber los jaque mate y ahogados.


**void b_jake()**

Detección de jaque en las blancas. SE detecta cuando el rey esta en jaque y se comprueban sus posibles movimientos, si hay movimientos posibles, es jake.
Lo mismo para las negras.


**int rb_enjake()**

Una función que lee la tabla en busca de jakes con la ayuda de la función de reyenjake2.


**void b_jakemate()**

Esta función detecta el jakemate. Básicamente si el rey esta en jake (rey en jake = 0 ) y no tiene movimientos posibles (número de movimientos posibles 
= 0).

Esta función detecta cuando el rey esta en jaque mate, usando el contador anterior para ver las posibilidades del rey , si este contador esta en cero, jake mate ( lo mismo para las negras).


**void b_reyaogado()**

si el rey no esta en jake pero no tiene movimientos disponibles se declara rey ahogado. Esta función comprueba las dos(lo mismo para las negras).


**void b_promocion()**

La promoción de los peones. (sinceramente mucho mas simple de hacer que lo anticipado). Buscamos peones en la ultima fila respecto a nuestro color y si el carácter coincide un switch case basta para reescribir su tipo de pieza, y como los movimientos se detectan según el carácter de la casilla seleccionada, no hay que hacer nasa especial.





3. HEATHERS:

**funciones.h**

Agrupa todas las funciones mencionadas anteriormente. 





4. FICHEROS:

**guardado.txt**

Este fichero funciona para el guardado de la partida. Incluirá el estado  de la partida en el que se ejecute el guardado.


**guardadonuevo.txt**

Este fichero contiene el inicio de una partida nueva. Se utiliza cuando alguno de los jugadores ha utilizado el menú de pausa en el transcurso de una partida para volver al menú principal e iniciar una nueva partida.


**Chess.txt**

Contiene en texto escrito de "Chess" que le da un mejor aspecto al inicio del menú principal.


**ColorDown.txt**

Contiene el color Jugador 1 y que se deberá de colocar en la parte inferior de la interfaz de juego.


**ColorUp.txt**

Contiene el color Jugador 2 y que se deberá de colocar en la parte superior de la interfaz de juego.


ColorJugador.txt**

Contiene el color Jugador elegido por el mismo previamente al inicio de la partida.


**Ganador1.txt**

Contiene el título de "Ganador 1" y que aparecerá al finalizar la partida por victoria.


**Ganador2.txt**

Contiene el título de "Ganador 2" y que aparecerá al finalizar la partida por victoria.


**NombreJugador.txt**

Contiene el nombre del jugador seleccionado por el mismo previamente al inicio de la partida.


**ReanudarPartida.txt**

Contiene en forma de valor numérico (0, 1 ó 2) el jugador que ha seleccionado el menú de pausa mediante el transcurso de la partida.


**SeleccionColor.txt**

Contiene en forma de valor numérico (1 ó 2) el color de fichas que ha seleccionado el jugador previo al inicio de la partida.

 