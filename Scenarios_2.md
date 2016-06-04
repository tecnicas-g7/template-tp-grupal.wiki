# Modo de Uso

## Actor Client
**Connect Game**: Conexión al puerto en donde esta cargado el juego

`> connect [IP]:[Puerto]  "`

**Help Game**: Solicita información sobre el juego indicado

**Play**: A través de los comando el cliente interactua con el juego, los mensajes son capturados por el servidor y enviados a Game.

**Exit**: Comando de salida/nacionalización de juego.

`> exit [Game]`

## Actor Server
Se ejecuta la clase Server, generamos un thread por juego cargado.

**Run Server**: Se inicia el Servidor

**Load Games**: Se cargan todos los juegos en puertos diferentes

`> load game [Game]`

`> [Game] loaded and listening on port [Puerto]`

**Stop Server**: Finalizacion del servidor


![](https://github.com/tecnicas-g7/template-tp-grupal/blob/master/4_mas_1_sc1.jpg)