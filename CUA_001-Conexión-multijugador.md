| Campo| Información|
| -----| ---- |
| Autor | CDRQ- 2/05/2021 |
| Nombre | Conexión multijugador. |
| Descripción | Desarrollar una interfaz que permita conectar con otro usuario |
| Datos entrada| Jugadores en lineal |
| Datos salida| Estado de la conexión |
| Actor | Usuario|
| Requerimiento(s)  base | RF_001, RF_004, RF_005, RF_006 |
| Precondiciones  | Iniciar el juego con un usuario |
| Postcondiciones | Ambos jugadores deben mantenerse en la partida|
| Mockup|  |

## Flujo

| Usuario| Sistema|
| -----| ---- |
|1. Iniciar sesión como usuario | |
| | 2. Verificar datos de entrada en la DB |
|3. Seleccionar la opción de multijugador| |
|5. Seleccionar tipo de multijugador (Online u Offline) | |
| | 6. Hacer emparejamiento con otro jugador |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Verificar datos de entrada | 2.2. Se ve un error donde los datos no fueron encontrados y se resaltan los datos no puestos  |
| 6. Hacer emparejamiento con otro jugador | 6.2. Se muestra un error de conexión"|