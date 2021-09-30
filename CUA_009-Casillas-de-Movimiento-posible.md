### Validar movimientos
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MAMR - 2/05/2021 |
| Nombre | Casillas de Movimiento posible |
| Descripción | Mostrar en el tablero al seleccionar una pieza (para las piezas que se encuentran habilitadas al jugador) las casillas donde es opcional realizar el movimiento o posible eliminación de la pieza del oponente. |
| Datos entrada| lista de jugadas |
| Datos salida| lista de jugadas |
| Actor | Jugador |
| Requerimiento(s)  base | RFA_002, RFA_007 |
| Precondiciones  | Cargar la lista de jugadas |
| Postcondiciones | N/A |
| Mockup| <p align = "center"><b>Se aprecia el movimiento y posibles del peon</b></p> <p align = "center"><img src = "https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Movimientos%20Posibles%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p>|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre la pieza a mover | 2. Resaltar la pieza seleccionada |
| | 3. validar si la pieza seleccionada es correcta|
| | 4. mostrar casillas activas posibles (color verde) para mover la pieza y posible para matar ficha (color rojo)|
| 5. hacer click sobre la casilla verde o roja para mover la pieza |7. mover la pieza a la casilla seleccionada |
| | 7. persistir el movimiento realizado|
 
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. validar si la pieza seleccionada es correcta | 3.1 validar si el jugador no se encuentra previamente en jaque |
| | 3.2 la pieza es del oponente se deshabilitan las casillas de movimiento y no se resalta la pieza seleccionada |
| | 2.3 esperar la selección de una pieza del jugador |
| -----| ---- |
| 3.1 validar si el jugador no se encuentra en jaque | 3.1.1 Mostrar en pantalla "el rey se encuentra amenazado por una pieza contrincante" |
| | 3.1.2 resaltar la pieza del rey y la pieza del oponente que realiza el jaque |
| | 3.1.3 esperar el movimiento de una pieza del jugador para prevenir el jaque |