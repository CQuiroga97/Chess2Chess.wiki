### Movimiento de piezas en el tablero de ajedrez
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MAMR - 2/05/2021 |
| Nombre | Movimiento de piezas. |
| Descripción | Elaborar el movimiento de las piezas en el tablero de ajedrez en contra movimiento, con el jugador que este habilitado para mover. |
| Datos entrada| lista de jugadas |
| Datos salida| lista de jugadas |
| Actor | jugador |
| Requerimiento(s)  base | RFA_003, RFA_002, RFA_004 |
| Precondiciones  | Cargar la lista de jugadas, pausar el tiempo del oponente, activar el tiempo del jugador |
| Postcondiciones | N/A |
| Mockup| <p align = "center"><b>Se activa al mover una de sus piezas en el tablero.</b></p> <p align = "center"><img src = "https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Movimientos%20Posibles%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p>|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre la pieza a mover | 2. Resaltar la pieza seleccionada |
| | 3. Mostrar las casillas disponibles para realizar el movimiento o eliminación de otra pieza  |
| 4. Seleccionar la casilla a donde es posible mover  | 5. Validar si la casilla es correcta en movimiento |
| | 6. cambiar la posición de la pieza a la casilla seleccionada |
| | 7. Persistir la información |
| | 8. activar el tiempo del oponente y pausar el tiempo del jugador |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Validar si la casilla es correcta en movimiento | 3.1. restablecer la pieza a su posicion original  |
|  | 3.2. Mensaje en pantalla "Movimiento invalido, la pieza ..."|