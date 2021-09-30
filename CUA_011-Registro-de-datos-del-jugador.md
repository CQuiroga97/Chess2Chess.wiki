### Registro de datos del jugador
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | MAMR - 2/05/2021 |
| Nombre | Registro de datos del jugador |
| Descripción | Persistir la información de nick o nombre de jugador y el avatar seleccionado de los predefinidos en la ventana de registro |
| Datos entrada| nombre del jugador |
| Datos salida| N/A |
| Actor | Jugador |
| Requerimiento(s)  base | RFA_009 |
| Precondiciones  | Cargar 3 avatares predefinidos |
| Postcondiciones | N/A |
| Mockup| <p align = "center"><b>Ventana de registro</b></p><p><img src = "https://github.com/mgueloU2/AjedrezMultijugadorMAMR/blob/main/Wiki_data/imagenes/img_REQUERIMIENTOS/Ventana%20de%20Registro%20(Realizado%20en%20Balsamiq).png" width = "600px" aligth = "600px"></p><br>|

## Flujo

| Actor | Sistema|
| -----| ---- |
| | 1. Mostrar la ventana de registro |
| 2. Registrar el nick o nombre del jugador | |
| 3. seleccionar un avatar | 4. validar que se han llenado los campos |
| | 5. habilitar el botón iniciar |
| | 6. persistir la información |
| | 7. mostrar los datos en la ventana de juego |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. validar que se han llenado los campos | 4.1 mensaje en pantalla "registrar nombre o nick" |
| | 4.2 mensaje en pantalla "seleccione un avatar" |
