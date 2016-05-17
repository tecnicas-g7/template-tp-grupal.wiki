### Primer habitación

Se estará creando la clase Room que es donde empezará el jugador. 
Items:

1. Fragmentos de objetos de barro: Serán de la clase Item con las acciones Pick y Drop, incluido en un objeto Container de nombre "cofre"/ "nicho Oscuro" con la acción OpenAction/CloseAction.

2. Frutos de una planta venenosa: Sería de la clase Container teniendo veneno con la acción OpenAction   renombrada a "examine". Al hacer "examine plant" el jugador estará envenado. 

3. Frutos de su antídoto natural: De la clase Item con las acciones Pick y Drink.

4. Mono durmiendo: Sera de la clase Item, el Jugador debera poseerlo para al momento de realizar la accion "pick lever".

5. Esqueletos:  Serán de la clase Item con las acciones Pick y Drop.

Palanca: Para salir del cuarto se agrega una leaveCondition al cuarto de RoomWithItemsCondition donde se chequeará si se encuentra el mono en los items del jugador.

Al cruzar a la siguiente habitación, la puerta se cierra por lo que el primer cuarto tendrá una puerta de la clase Door para ir a la siguiente habitación, pero la siguiente habitación no tendrá una puerta para volver. 

Problemas: 
No contemplamos que un player del tipo autonomo interactue con objetos.

### Segunda habitación

En esta habitación hay un río por lo que se modela cada lado del rió como una habitación distinta. La soga para cruzar al otro lado es de la clase Door y ambas habitaciones la tienen para poder ir y volver. 

El disco más grande de los pilares actúa como llave a la próxima habitación por lo que se creará una puerta Door donde su atributo key será el disco. 

Pilares:
Debemos modificar la clase HanoiTower para contemplar los tres pilares que empiezan con piezas completando la restricción planteado en el enunciado "los pilares la derecha deben ser contener piezas de menor tamaño de los de la izquierda", los pilares se agregaran a la habitación inicial. 
3 pilares vacíos se agregaran a la segunda habitación.

Problemas:
No contemplamos que un player del tipo autonomo interactue con objetos.

### Tercera habitación

Al entrar a la última habitación habrá un arqueólogo de la clase Item con la acción Talk que resultará en el arqueólogo tomando el disco. 

Para chequear las condiciones de ganar el juego tendrá las dos condiciones PlayerStateCondition para el veneno e InventoryCondition para el disco. 