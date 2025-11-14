## Requisitos previos
- Node.js v18+
- MySQL 8+
- NPM o Yarn
- Git

## 1. Clonar el repositorio
```bash
git clone 
cd sislab

2. Configuración del backend
cd backend
cp .env.example .env
Editar las variables del .env:
DB_HOST=localhost
DB_USER=root
DB_PASS=tu_clave
DB_NAME=sislab
JWT_SECRET=clave_secreta
Instalar dependencias:
npm install
Migrar base de datos:

npm run migrate
Ejecutar servidor:
bash
Copiar código
npm start

3. Configuración del frontend
bash
Copiar código
cd frontend
npm install
npm run dev
Ejecución inicial
Frontend disponible en: http://localhost:5173/

Backend disponible en: http://localhost:3000/

# Uso del Sistema
## Inicio de sesión
1. Accede al sistema desde el navegador.
2. Introduce tu usuario y contraseña.

## Funcionalidades principales
### Para docentes
- Crear y administrar reservaciones.
- Consultar disponibilidad del laboratorio.
- Descargar reportes de asistencia.

### Para alumnos
- Ver horarios disponibles.
- Consultar qué grupos están utilizando el laboratorio.
- Ver su historial de entradas.

### Para administradores
- Control completo de usuarios.
- Visualización en tiempo real de laboratorios.
- Generar reportes generales o por semana/mes.

## Ejemplo de uso (Docente)
1. Ir a **Reservar laboratorio**.
2. Seleccionar fecha, laboratorio y horario.
3. Confirmar la reservación.


