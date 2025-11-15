# Introducción

## Objetivo del proyecto
El objetivo de SISLAB es centralizar y automatizar la gestión de laboratorios de cómputo, reemplazando procesos manuales que generan errores, duplicidad de horarios o mal uso de los recursos.

## Alcance
### ✔ Incluye
* Gestión de usuarios (Admin, Docente, Alumno)
* Gestión de laboratorios y horarios
* Registro de asistencias mediante código QR
* Generación de reportes para docentes y administradores
* Consulta de historial de asistencias

### ✖ No incluye
* Integración con sistemas externos de la universidad
* Control físico de entrada a laboratorios
* Gestión de equipos de cómputo

## Tecnologías usadas
* **Backend**: Node.js, Express, JSON Web Token, bcrypt.js
* **Frontend**: React, React Router, qrcode.react
* ** Base de datos**: PostgreSQL
* **Herramientas adicionales**: Axios, Multer, PDFKit
