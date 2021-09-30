| Campo| Información|
| -----| ---- |
| Autor | CDRQ- 2/05/2021 |
| Nombre | Mostrar reglas. |
| Descripción | Mostrar las reglas de juego según la pagina web en el requerimiento |
| Datos entrada| Ninguno |
| Datos salida| Reglas del ajedrez |
| Actor | Usuario|
| Requerimiento(s)  base | RF_002 |
| Precondiciones  | Iniciar el juego con un usuario |
| Postcondiciones | Ninguna|
| Mockup|  |

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Iniciar sesión como usuario | |
| | 2. Verificar datos de entrada en la DB |
|3. Seleccionar la opción de reglas| |
| | 4. Muestra una pantalla con las reglas de (https://www.flyordie.com/games/help/chess/es/games_rules_chess.html) |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Verificar datos de entrada | 2.2. Se ve un error donde los datos no fueron encontrados y se resaltan los datos no puestos  |