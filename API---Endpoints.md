## Principales endpoints
![alt](https://github.com/SayuriHerRey/ImagSISLAB-Wiki/blob/main/Captura%20de%20pantalla%202025-11-15%20170036.png)

## Ejemplo (cURL)
curl -X POST http://localhost:3000/login \
-H "Content-Type: application/json" \
-d '{"usuario":"admin","password":"1234"}'

## Autenticación
* Basada en JWT
* Asignación de roles (admin/docente/alumno)
* Protección por middleware