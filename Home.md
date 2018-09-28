Dots es un juego multijugador con un enfoque didáctico. Este proyecto forma parte del curso de Algoritmos y estructuras de Datos I, de la carrera de Ingeniería en computadores del Instituto Tecnológico de Costa Rica.

## El juego
En el juego se tiene una malla de puntos, cada jugador puede trazar una linea entre puntos adyacentes por turno, al jugador que cierre una figura (sin importar si es regular o no) se le añaden los puntos que dicha figura da. 

Los puntos que una cierta figura otorga están determinados por:
* Cantidad de segmentos de los que está compuesta la figura.
* Complejidad de la figura.

Gana el jugador con más puntos cuando ya no haya manera de realizar más conexiones.


### Diagrama de Componentes
A continuación se muestra el diagrama de Componentes utilizado:
![diagramacomponentes](https://user-images.githubusercontent.com/38987619/46238163-ba911f00-c346-11e8-837a-b48ada52a8ff.png)

### Diagrama de clases
El siguiente es el diagrama de clases inicial del proyecto, en formato UML:
![Diagrama de clases inicial](https://user-images.githubusercontent.com/20309231/45789265-030c5680-bc3c-11e8-8d77-298fa0bc5bc8.png)



## La pantalla de espera
El juego es multijugador, pero solo dos jugadores tienen acceso a la pantalla del juego, antes de empezar a jugar los jugadores tienen que esperar a que la partida activa termine y ser emparejados con otro jugador. 

Siempre juegan los primeros dos jugadores en entrar a la cola de espera.