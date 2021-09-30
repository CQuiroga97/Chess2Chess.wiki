### Lista de Jugadas
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MAMR - 2/05/2021 |
| Nombre | Lista de Jugadas en la partida |
| Descripción | almacenar y mostrar los movimientos realizados durante la partida para el jugador y el oponente |
| Datos entrada| lista de jugadas |
| Datos salida| lista de jugadas |
| Actor | Jugador |
| Requerimiento(s)  base | RFA_001, RFA_005 |
| Precondiciones  | Retorna el turno para mover al Oponente o al Jugador |
| Postcondiciones | N/A |
| Mockup| <h3 align = "center"><b><u>La lista es visible en la parte derecha de la ventana al lado del tablero de juego</u></b></h3> <p align = "center"><img src = "https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Ventana%20de%20Juego%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p>|

## Flujo

| Actor | Sistema|
| -----| ---- |
| | 1. Mostrar en la Tabla lista de jugadas los movimientos realizados (hasta el momento)|
| 2. Hacer click sobre la pieza a mover | 3.[CASO DE USO 01 <a href = "https://github.com/mgueloU2/AjedrezMultijugadorMAMR/wiki/CUA_001-Movimiento-de-piezas"><b>CUA_001 Movimiento de piezas.</b></a>] |
| 3. Seleccionar la casilla a donde es posible mover | 4. Validar si la casilla es correcta en movimiento |
| | 5. persistir la información del movimiento de la pieza en la lista de jugadas|
| | 6. Mostrar en la Tabla lista de jugadas los movimientos realizados (hasta el momento) |
| | 7. Enviar la lista de jugadas al oponente |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Validar si la casilla es correcta en movimiento | 4.1. restablecer la pieza a su posicion original  |
|  | 4.2. Mensaje en pantalla "Movimiento invalido, la pieza ..."|
