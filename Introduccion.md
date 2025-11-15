## Objetivo del proyecto 
Desarrollar un sistema que automatice la gestión de horarios de los laboratorios de cómputo, permitiendo asignaciones sin conflicto, registro de asistencias y generación de reportes en tiempo real.

## Alcance
**El sistema incluye:**
* Gestión de usuarios (administrador, docente, alumno)
* Asignación y consulta de horarios
* Registro de asistencias mediante código QR
* Generación de reportes
* Consulta de disponibilidad en tiempo real

**El sistema no incluye:**
* Integración con sistemas escolares externos
* Control físico de acceso
* Gestión de inventario de laboratorio

## Tecnologías utilizadas
* **Backend**: Node.js, Express, JWT, bcrypt.js
* **Frontend**: React, React Router, qrcode.react
* **Base de datos**: PostgreSQL
* **Herramientas adicionales**: Axios, Multer, PDFKit