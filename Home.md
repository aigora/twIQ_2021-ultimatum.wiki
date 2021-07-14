¡Bienvenido a la wiki de ULTIMATUM! Para este proyecto nos inspiramos en 2 cosas: en una imagen de internet y en uno de los primeros ejercicios que hicimos en nuestro primer contacto con la programación. Nos propusimos plantear el reto de piedra, papel y tijera y hacerlo más complicado sin la necesidad de usar 1000 condicionales en el programa.

![](https://qph.fs.quoracdn.net/main-qimg-60e36fac4bda68c22fac9002e5b6cf38)


Nuestro reto fue inspirado en esta imagen, y nos planteamos cuál sería la mejor manera de programarlo y llevar a cabo el trabajo.  Como veis hay muchas más figuras que un simple piedra, papel y tijera. En total hay 15 figuras y el ganador lo determina el sentido de la flecha. Si nos fijamos cada figura gana a  los 7 siguientes y pierde con los otros 7. Por lo tanto mantener el orden de las figuras es vital para simplificar el programa. 

**_CÓDIGO_**


Para empezar añadimos las siguientes librerías:


![](https://github.com/aigora/twIQ_2021-ultimatum/blob/master/imagenes/captura%201.png)

Después con un vector de estructura, ordenamos y nombramos los personajes para facilitar al usuario el juego.

struct figuras{
        char nombre[30];
        int num;
};



Nada más abrir el compildor nos salta el menú del juego, el cuál el jugador debe decidir qué hacer.

![](https://github.com/aigora/twIQ_2021-ultimatum/blob/master/imagenes/captura%204.png)


La idea principal del juego era pedir al usuario que elija un número con una figura asignada y que con el comando random, el ordenador elija otro número. 

![](https://github.com/aigora/twIQ_2021-ultimatum/blob/master/imagenes/ccaptura%205.png)

Con el siguiente bucle hicimos que se imprimiera el nombre de la figura correspondiente con el número elegido para que el jugador sepa cuál era su elección. Como dijimos anteriormente,el orden era vital. Si el ordenador sacaba una figura correspondiente con las 7 siguientes, ganaba el jugador, si la figura no era ninguna de esas ganaba el ordenador, sin embargo si tenían el mismo número, empataban.


![](https://github.com/aigora/twIQ_2021-ultimatum/blob/master/imagenes/captura6.png)

Y así sucesivamente era la dinámica del juego. 



Hemos usado ficheros para guardar la ultima partida ganada de tal forma que el jugador sepa si ha perdido, ganada o empatado mas claramente la partida.

