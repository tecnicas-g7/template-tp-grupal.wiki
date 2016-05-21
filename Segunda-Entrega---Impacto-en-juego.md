## Segunda Entrega - Impacto en juego
* **Nos gustaría que se pudiera modelar el paso del tiempo, para que luego de un tiempo determinado, el bibliotecario, si es que tomo licor, se despierte y a menos que estemos en el sótano, nos encuentra y perdemos el juego.**

Para modelar el paso del tiempo optamos por agregar en el Controller , al interpretar los comandos la actualizacion del Time. 

Se implementaría, mediante el patrón Observer, el Observable Time. y un Observer Librarian. Esto dejaria el modelo abierto para futuras implementaciones relacionadas al tiempo.

El Observer del tiempo seria Librarian, que al actualizarse cambia el estado del Librarian por “Con Resaca”

![My Alt Text](../blob/master/wiki1.png?raw=true)

El Game tendria asociados 3 condiciones para perder:

1. Una ya implementada seria  del estado del Librarian, a “con resaca”

2. Que se encientren 2 players, el jugador y el librarian, en la misma habitación

3. Que no se encuentren en el sotano

![My Alt Text](../blob/master/wiki2.png?raw=true)

Por lo tanto en el core habría que agregar:
Clases: Time Librarian PlayerSameRoomCondition NoitInRoomCondition
Interfaces: Observer y Subject
modificar: Controller 

* **Nos gustaría que se pudiera dar movimiento random entre habitaciones a otros objetos en el juego, por ejemplo que el bibliotecario pueda salir a buscarnos, pasando de habitación en habitación cada tanto tiempo**

Para poder agregar movimento al Librarian reutilizaria las clases comentadas en el punto anterior. 
Adicionalmente agregagamos una clase Movement la cual se asocia a un Player(Librarian) y Locations en las que se puede mover el Player. 

La clase Movimiento implementa Observer y se lo asocia a Time. De esta forma podemos controlar la cantidad de tiempo que permanece el Plater en una Location.

Cada tanto tiempo, Movimiento traslada al Player a alguna Location continua determinada al azar y que se encuentre en la lista definida en Movement.

Una Condition se encarga de validar cuando el Librarian encuentra al Player


![My Alt Text](../blob/master/wiki3.png?raw=true)