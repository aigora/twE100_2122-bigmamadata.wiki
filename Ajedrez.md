Welcome to the twE100_2122-bigmamadata wiki!

1. Tutorial de juego:

Después de seleccionar los nombres y asignar los colores de las piezas comienza el juego. Para mover pieza hay que escribir el numero de la columna y luego la fila, seleccionando una casilla y luego se escribe la posición final,(EJ: " 6.1 a 5.1") hay que escribirlo de esa forma precisa para que el programa lo lea. A partir de aquí se jugaría de forma normal.



***



2. FUNCIONES:

Nuestro código consta de un gran numero de funciones con complejas funcionalidades, aqui os voy ha explicar una a una su proposito.

(aqui explica las tullas pablo)

**void mainchess()**

Esta función es la principal para el juego del ajedrez, todas las funciones que trabajan para el funcionamiento de el juego serán ejecutadas en esta. Donde se imprime la tabla, se organizan los turnos y se compraba el estado de la partida.

**void tabla();**

esta función es la mas simple y la mas importante al mismo tiempo.
Su propósito es imprimir la tabla con los movimientos actualizados en cada turno, desgraciadamente hay un pequeño glitch que muebe lodas las piezas del tablero y las junta, creando una tabla un poco mas confusa pero todavía perfectamente funcional.

**int mov_valido2(struct COORDENADAS Curr,struct COORDENADAS New);**

Para saber que movimientos son balidos vamos ha recurrir a un sistema de parámetros que incluyan numerosos "if else if" para restringir el movimiento de cada pieza , si en se detecta cualquier caso distinto al valido se devolverá un 1 que para nuestro programa significara que no es posible ese movimiento y por lo tanto no quedara guardado, si es valido se devolverá un 0.

**int mov_valido(struct COORDENADAS Curr,struct COORDENADAS New)**

deteccion de los limites de movimiento de las piezas, por ejemplo si el rey esta en jake o en jakemate

**int b_total_mov_validos()**

Una simple funcion para contar el numero de movimientos validos totales de cualquier pieza blanca, hay otra función que hace lo mismo para las negras

**int rn_enjake2(struct COORDENADAS Curr)**

Esta funcion nos va ha detectar como todas las piezas podrían poner en jake al rey. Para esto vamos ha usar una estrategia similar de 0 y 1 como en los movimientos. Básicamente para cada pieza vamos ha trazar un camino de coordenadas y si el rey no se encuentra en es camino se devolverá un uno ,en cuanto el rey este en jake se devolverá un 0 ,asi sabremos que estamos en jake. Y esta funcion sera crucial para saber los jaque mate y ahogados.

**void b_jake()**

deteccion de jaque en las blancas. SE detecta cuando el rey esta en jaque y se comprueban sus posibles movimientos, si hay movimientos posibles, es jake.
lo mismo para las negras.


**int rb_enjake()**

una funcion que lee a labla en bnusca de jakes con la alluda de la funcion de reyenjake2.

**void b_jakemate()**

Esta funcion detecta el jakemate. basicamente si el rey esta en jake (rey en jake = 0 ) y  no tiene  movimentos posibles(numero de movimientos posibles =0)

 esta funcion detecta cuando el rey esta en jaque mate, usando el contador anterior para ver las posibilidades del rey , si este contaodr esta en cero, jake mate ( lo mismo para las negras)

**void b_reyaogado()**

si el rey no esta en jake pero no tiene movimientos disponibles se declara rey aogado. Esta funcion comprueba las dos(lo mismo para las negras)

**void b_promocion()**

La promoción de los peones. (sinceramente mucho mas simple de hacer que lo anticipado). Buscamos peones en la ultima fila respecto a nuestro color y si el carácter coincide un switch case basta para reescribir su tipo de pieza, y como los movimientos se detectan según el carácter de la casilla seleccionada ,no hay que hacer nasa especial.


***
3. HEATHERS:

** funciones.h**

Agrupa todas las funciones mencionadas anteriormente. 
***

4. FICHEROS:

**guardado.txt**

Este fichero funciona para el guardado de la partida. Incluirá el estado  de la partida en el que se ejecute el guardado.

(aqui pablo pon los tullos)



 