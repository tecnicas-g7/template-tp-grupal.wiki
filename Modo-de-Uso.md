# Modo de Uso
## Client
Ejecución de Cliente, por comando:

`> connect 127.0.0.1:[Puerto]  "Conexion al puerto en donde esta cargado el juego`

Comando de salida:

`> exit [Game]`

## Server
Se ejecuta la clase Server, generamos un thread por juego cargado.
El motor levanta genera un listado de posibles juegos instanciados y los asigna aun thread diferente:

`> load game [Game]`

`> [Game] loaded and listening on port [Puerto]`