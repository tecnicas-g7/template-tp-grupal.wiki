# Informe GRUPO 7 

* [Modelo Inicial](https://github.com/tecnicas-g7/template-tp-grupal/wiki/Documentaci%C3%B3n#modelo)
* [Modelo Final](https://github.com/tecnicas-g7/template-tp-grupal/wiki/Documentaci%C3%B3n#modelofinal)
* [Patrones](https://github.com/tecnicas-g7/template-tp-grupal/wiki/Documentaci%C3%B3n#patrones)

## Modelo Inicial
Entrega 1

![inicio](https://cloud.githubusercontent.com/assets/17775593/15378621/7ad9a624-1d3b-11e6-997d-357c410a468d.jpg)

* Server:
Procesa los comandos enviados por el cliente.
Dentro de la clase Server generara un thread por cada juego seleccionado.
El server espera comandos indicados: Help/Connect ip:port/exit.

* Client: 
Con el comando: Connect ip:port inicia la comunicación al Servidor el cual ejecutara el juego seleccionado.

* Game Server: Los juegos son clases separadas, las mismas utilizan las clases del modelo: Room, Door, Container, item.

![game](https://cloud.githubusercontent.com/assets/17775593/15378380/4a12d6ac-1d39-11e6-8642-03cfe323e76c.jpg)

### Problemas
El modelo no es lo suficientemente abstracto dado que uno de los problemas mas grandes fue separar los juegos y combinarlos con otros, por esta razón debemos tomar otro rumbo con las acciones definidas: sacamos pick, que incluía al player como destino implícito, y lo pasaríamos a move, que tendría el origen y el destino.
Uno de los cambios planteados para la segunda entrega fue generalizar las clases particulares: Room, Door.
Se generaron nuevas clases para tal fin: Location, Linker.


## Modelo Final
<Diagrama Final>

* Jar: MultiProject , submodulos/apartados por Juego (definido en la primera entrega) que implementan Gamebuilder. Cada juego deberá contar con una carpeta SRC con el código propiamente dicho y un main.java. 
Los jars se generan a través del gradle build creándose en la carpeta Build.

* Message: Archivo de mensajes "message.properties", esto permite indicar mensajes personalizados.

* Engine: Core posee las clases que componen a los juegos, cada módulo posee un main correspondiente.


### Mejoras 
Action: pasar a ser una clase abstracta, y no interface como estaba planteado inicialmente.

## Patrones
Composite: Se utiliza para la generación de contenedores en el modelo. Los contenedores pueden ser cajas, baúles o armarios. En una caja puede haber solamente un ítem, mientras que los baúles o armarios pueden contener varios ítems o cajas.

## Modelo Entrega 2

###Juego

![juego](https://cloud.githubusercontent.com/assets/4104106/15446219/c1583ac0-1eee-11e6-819b-6da4565a37fb.PNG)

###Items

![items](https://cloud.githubusercontent.com/assets/4104106/15446227/e85857d6-1eee-11e6-9fa8-97e76c4e6772.PNG)

###Acciones

![acciones](https://cloud.githubusercontent.com/assets/4104106/15446177/af9dc26a-1eed-11e6-9740-1f1dfc755a29.PNG)
