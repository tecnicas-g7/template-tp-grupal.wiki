Objetivo: Para su representación se puede usar un diagrama de casos de uso acompañado de descripciones textuales de los escenarios. Las otras vistas deben permitir comprender la manera en que los escenarios de casos de uso son soportados por la arquitectura.

# Modo de Uso
## Client
Ejecución de Cliente, por comando:

`> connect [IP]:[Puerto]  "Conexion al puerto en donde esta cargado el juego`

Comando de salida:

`> exit [Game]`

## Server
Se ejecuta la clase Server, generamos un thread por juego cargado.
El motor levanta genera un listado de posibles juegos instanciados y los asigna aun thread diferente:

`> load game [Game]`

`> [Game] loaded and listening on port [Puerto]`

Los comandos son interpretados por el engine, la clase Controller interpreta los mensajes recibidos hasta que las condiciones de WIN / LOSE se cumplan.