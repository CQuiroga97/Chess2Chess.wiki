### Control de tiempo en la partida
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MAMR - 2/05/2021 |
| Nombre | Control de tiempo en la partida |
| Descripción | habilitar/deshabilitar el tiempo restante del jugador y del oponente, finalizar la partida si se ah terminado el tiempo del jugador o del oponente, mostrar el tiempo actual de la partida |
| Datos entrada| lista de jugadas |
| Datos salida| lista de jugadas |
| Actor | Jugador |
| Requerimiento(s)  base | RFA_004 |
| Precondiciones  | Cargar la lista de jugadas, pausar el tiempo del oponente, activar el tiempo del jugador (Cuando Retorna el turno al Jugador o el Oponente) |
| Postcondiciones | N/A |
| Mockup| <p align = "center"><b>Se activa el tiempo al mover una de sus piezas en el tablero.(El temporizador cambia de color cuando esta deshabilitado o activado)</b></p> <p align = "center"><img src = "https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Movimientos%20Posibles%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p>|

## Flujo

| Actor | Sistema|
| -----| ---- |
| | 1. Retorna el turno al Jugador o al Oponente |
| | 2. validar si el jugador dispone aun de tiempo en la partida |
| | 3. habilitar las piezas correspondientes del jugador |
| 4. Hacer click sobre la pieza a mover | |
| 5. Seleccionar la casilla a donde es posible mover | 6. Validar si la casilla es correcta en movimiento |
| | 7. cambiar la posicion de la pieza seleccionada |
| | 8. Persistir la información |
| | 9. Pasar el turno (<b>ej:</b> activar el tiempo del oponente y pausar el tiempo del jugador) |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. validar si el jugador dispone aun de tiempo en la partida | 1.1 se pausara el contador de tiempo general |
| | 2.2 validar el contador que no tenga tiempo restante en el contador |
| | 2.3 persistir el listado de jugadas |
| | 2.4 mensaje en pantalla "partida finalizada por tiempo el ganador es ..." |
| | 2.5 mostrar ventana final con el listado de jugadas y el tiempo empleado |
| - - - | - - - |
| 2.2 validar el contador que no tenga tiempo restante en el contador | 2.2.1 verificar el tiempo del jugador que ha llegado a 00:00 |
| | 2.2.2 persistir la información para tomar el dato del jugador como perdedor |
| | 2.2.3 enviar el jugador al mensaje en pantalla <b>paso 2.4</b>|
