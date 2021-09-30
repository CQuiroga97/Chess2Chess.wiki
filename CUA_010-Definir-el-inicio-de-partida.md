### Definir el inicio de partida
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MAMR - 2/05/2021 |
| Nombre | Definir el inicio de partida |
| Descripción | Establecer quien empieza con las piezas negras o blancas en la partida, resuelto aleatoriamente |
| Datos entrada| N/A |
| Datos salida| piezas del jugador |
| Actor | Jugador |
| Requerimiento(s)  base | RFA_008 |
| Precondiciones  | Cargar datos del jugador y del oponente |
| Postcondiciones | N/A |
| Mockup| <p align = "center"><b>Ventana de inicio girar moneda</b></p><p><img src ="https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Ventana%20de%20Inicio%20Girar%20Moneda%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p><br><p align = "center"><b>Seleccionar Saque</b></p><p><img src ="https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Seleccionar%20Saque%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p><br>|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. hacer click en iniciar partida| 2. iniciar ventana de moneda de saque |
| | 3. generar número random del jugador  |
| | 4. obtener y comparar numero random del oponente y del jugador comparando el mayor |
| | 5. mostrar la moneda con la pieza correspondiente al jugador o al oponente|
| | 6. cerrar ventana moneda de saque |
| | 7. pasar a la ventana del tablero de juego |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. obtener y comparar número random del oponente y del jugador comparando el mayor (números random iguales) | 4.1 se piden nuevamente números random al jugador y oponente |
| | 4.2 se comparan que sean diferentes |
| | 4.2 se define con que piezas inicia cada jugador |