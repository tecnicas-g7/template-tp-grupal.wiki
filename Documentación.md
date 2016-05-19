# Informe GRUPO 7 

* [Modelo Inicial](https://github.com/tecnicas-g7/template-tp-grupal/wiki/Documentaci%C3%B3n#modelo)
* [Modelo Final](https://github.com/tecnicas-g7/template-tp-grupal/wiki/Documentaci%C3%B3n#modelofinal)
* [Patrones](https://github.com/tecnicas-g7/template-tp-grupal/wiki/Documentaci%C3%B3n#patrones)

## Modelo Inicial
Entrega 1

![inicio](https://cloud.githubusercontent.com/assets/17775593/15378621/7ad9a624-1d3b-11e6-997d-357c410a468d.jpg)

* Server : 
Procesa los comandos enviados por el cliente.
Dentro de la clase Server generara un thread por cada juego seleccionado.
El server espera comandos indicados : Help/Connect ip:port/exit.

* Client : 
Con el comando: Connect ip:port inicia la comunicación al Servidor el cual ejecutara el juego seleccionado.

* Game Server : Los juegos son clases separadas, las mismas utilizan las clases del modelo : Room, Door, Container, item.

![game](https://cloud.githubusercontent.com/assets/17775593/15378380/4a12d6ac-1d39-11e6-8642-03cfe323e76c.jpg)

### Problemas
El modelo no es lo suficientemente abstracto dado que uno de los problemas mas grandes fue separar los juegos y combinarlos con otros, por esta razon debemos tomar otro rumbo con las acciones definidas : sacamos pick, que incluía al player como destino implícito, y lo pasariasmo a move, que tendría el origen y el destino.
Uno de los cambios planteados para la segunda entrega fue generalizar las clases particulares: Room, Door.
Se generaron nuevas clases para tal fin: Location, Linker.


## Modelo Final
<Diagrama Final>

* Jar: MultiProject , submodulos/apartados por Juego (definido en la primera entrega) que implementan Gamebuilder. Cada juego debera contar con una carpeta SRC con el codigo propiamente dicho y un main.java. 
Los jars se generan atravez del gradle build creandose en la carpeta Build.

* Message : Archivo de mensajes "message.properties", esto permite indicar mensajes personalizados.

* Engine: Core posee las clases que componen a los juegos, cada módulo posee un main correspondiente.


### Mejoras 
Action : pasar a ser una clase abstracta, y no interface como estaba planteado inicialmente.

## Patrones
Composite : Se utiliza para la generación de contenedores en el modelo. Los contenedores pueden ser cajas, baúles o armarios. En una caja puede haber solamente un ítem, mientras que los baúles o armarios pueden contener varios ítems o cajas.