## Segunda Entrega - Impacto en juego
* Nos gustaría que se pudiera modelar el paso del tiempo, para que luego de un tiempo determinado, el bibliotecario, si es que tomo licor, se despierte y a menos que estemos en el sótano, nos encuentra y
perdemos el juego.

Para modelar el paso del tiempo optamos por agregar en el Controller, al interpretar los comandos la actualización del Time. 
Se implementaría, mediante el patrón Observer, el Observable Time. y un Observer Librarian. Esto dejaría el modelo abierto para futuras implementaciones relacionadas al tiempo.
El Observer del tiempo seria Librarian, que al actualizarse cambia el estado del Librarian por “Con Resaca”

![My Alt Text](../blob/master/wiki1.png?raw=true)

El Game tendría asociados 3 condiciones para perder:
_1 ya implementada seria  del estado del Librarian, a “con resaca”
_Que se encientren 2 players, el jugador y el librarian, en la misma habitación
_Que no se encuentren en el sótano.

![My Alt Text](../blob/master/wiki2.png?raw=true)

Por lo tanto en el core habría que agregar:
Clases: Time Librarian PlayerSameRoomCondition NoitInRoomCondition
Interfaces: Observer y Subject
modificar: Controller 