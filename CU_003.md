| Campo| Información|
| -----| ---- |
| Autor | CDRQ- 2/05/2021 |
| Nombre | Registro. |
| Descripción | Registrar los datos del usuario |
| Datos entrada| Id, nombre, apellido, correo electrónico, número de contacto, contraseña, la edad y el nivel de habilidad en el juego |
| Datos salida| Estado del registro |
| Actor | Usuario|
| Requerimiento(s)  base | RF_004, RF_007 |
| Precondiciones  | El usuario debe tener acceso a internet y el usuario debe estar disponible|
| Postcondiciones | Ninguna|
| Mockup|  |

## Flujo

| Actor | Sistema|
| -----| ---- |
|1. Iniciar el aplicativo | |
|2. Dar clic en crear cuenta | |
| | 3. Mostrar los campos donde se debe llenar la información|
|4. Agregar la información y dar clic en registrarse | |
| | 5. Mostrar en una alerta el estado del registro |


## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. Agregar la información y dar clic en registrarse | 2.2. Se muestran los campos que aun están sin llenar 2.3. Se muestra una alerta que diga que el usuario ya esta en uso|