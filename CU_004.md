| Campo| Información|
| -----| ---- |
| Autor | CDRQ- 2/05/2021 |
| Nombre | Jugar con reglas |
| Descripción | Hacer movimientos en la partida que estén de acuerdo a las reglas |
| Datos entrada| Ficha a mover y espacio donde mover |
| Datos salida| Movimiento |
| Actor | Usuario|
| Requerimiento(s)  base | RF_002, RF_008 |
| Precondiciones  | Iniciar el juego con un usuario, acceder al modulo de juego (Multijugador local u online) |
| Postcondiciones | Ambos jugadores deben mantenerse en la partida|
| Mockup|  |

## Flujo

| Actor | Sistema|
| -----| ---- |
|Ajedrez| 1. Empezar a restar segundos del contador del jugador|
|Usuario| 2. Seleccionar una ficha para mover | 
|Ajedrez| 3. Verificar si el jugador actual se encuentra en jaque y puede usar otra ficha que no sea el rey |
|Usuario| 4. Seleccionar la cuadriculo donde se moverá|
|Ajedrez| 5. Verificar si la ficha puede moverse en esa dirección |
|Ajedrez| 6. Mostrar el movimiento a ambos jugadores |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. Empezar a restar segundos del contador del jugador | 1.2. Si los segundos llegan a 0, el jugador pierde automáticamente |
| 3. Verificar si el jugador actual se encuentra en jaque y puede usar otra ficha que no sea el rey  | 3.2. Se muestran las fichas que puede jugar|
| 5. Verificar si la ficha puede moverse en esa dirección | 5.1. Mostrar un mensaje que diga "No es posible realizar el movimiento"