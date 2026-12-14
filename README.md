# LabManager — Frontend

Aplicación web en Angular 21 y Bootstrap 5 para consultar el catálogo de equipo de laboratorio, solicitar y seguir préstamos de alumnos, y administrar el inventario.

- Demo desplegado: [labmanager-front.vercel.app](https://labmanager-front.vercel.app)
- Backend del proyecto: [labmanager-backend](https://github.com/Javierszn/labmanager-backend)

## Stack

- Angular 21 y TypeScript
- Bootstrap 5
- RxJS
- Vitest

## Vistas y control de acceso

- **Vistas públicas**: inicio (`/home`), catálogo de equipos (`/catalogo`) e inicio de sesión (`/login`, con `noAuthGuard`).
- **Portal del alumno (`authGuard`)**: historial de préstamos (`/alumno/historial`) y perfil (`/alumno/perfil`).
- **Administración (`authGuard` y `adminGuard`)**: gestión de inventario y solicitudes (`/admin/inventario`).

## Ejecución en local

```bash
npm install
npm start
```

Abre `http://localhost:4200`. Los servicios en `src/app/services/` apuntan por defecto a `http://localhost:3000/api` para trabajar junto con `labmanager-backend`.

Otros scripts:

- `npm run build` — genera el build de producción.
- `npm test` — ejecuta las pruebas con Vitest.
