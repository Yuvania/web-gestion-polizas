# Interfaz web de gestión de pólizas

Aplicación web para administrar pólizas de seguros y asegurados. Permite iniciar sesión, consultar y buscar pólizas, y registrar, editar y eliminar pólizas y asegurados desde un panel de administración.

El proyecto se desarrolló como solución a una prueba técnica de desarrollo de software. Consume la API REST del repositorio [api-gestion-polizas](https://github.com/Yuvania/api-gestion-polizas).

## Funcionalidades

- **Inicio de sesión** contra la API y protección de las rutas del panel.
- **Panel principal** con navegación lateral y barra superior.
- **Asegurados:** listado, registro, edición y eliminación.
- **Pólizas:** listado, búsqueda con filtros (número de póliza, tipo, fecha de vencimiento, cédula y nombre del asegurado), registro, edición y eliminación.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Biblioteca de interfaz | React 19 con TypeScript 5 |
| Herramienta de construcción | Vite 6 |
| Navegación | React Router 7 |
| Comunicación con la API | Axios y Fetch API |
| Estilos | Bootstrap 5 y React Icons |
| Calidad de código | ESLint 9 con typescript-eslint |

## Estructura del proyecto

| Carpeta | Contenido |
|---|---|
| `src/api/` | Cliente HTTP y servicios de asegurados y pólizas |
| `src/auth/` | Servicio de autenticación, contexto de sesión y ruta protegida |
| `src/paginas/` | Pantallas: inicio de sesión, panel, asegurados y pólizas |
| `src/componentes/` | Barra lateral, barra superior y estructura del panel |
| `src/interfaces/` | Tipos de TypeScript del dominio |
| `src/routes/` | Definición de rutas |

## Rutas

| Ruta | Pantalla |
|---|---|
| `/` | Inicio de sesión |
| `/dashboard` | Panel principal |
| `/dashboard/asegurados` | Listado de asegurados |
| `/dashboard/asegurados/nuevo` y `/dashboard/asegurados/editar/:cedulaAsegurado` | Registro y edición de un asegurado |
| `/dashboard/polizas` | Listado y búsqueda de pólizas |
| `/dashboard/polizas/nueva` y `/dashboard/polizas/editar/:numeroPoliza` | Registro y edición de una póliza |

## Requisitos

- Node.js 18 o superior y npm
- La API [api-gestion-polizas](https://github.com/Yuvania/api-gestion-polizas) en ejecución, con su base de datos creada

## Instalación y ejecución

```bash
git clone https://github.com/Yuvania/web-gestion-polizas
cd web-gestion-polizas
npm install
npm run dev
```

La aplicación queda disponible en la dirección que indica Vite (por defecto, `http://localhost:5173`).

La interfaz espera la API en `https://localhost:7019/api`. Si la API corre en otra dirección, actualice `baseURL` en `src/api/axiosClient.ts` y la dirección de inicio de sesión en `src/auth/authService.ts`.

## Scripts

| Comando | Acción |
|---|---|
| `npm run dev` | Servidor de desarrollo con recarga automática |
| `npm run build` | Verificación de tipos y compilación para producción |
| `npm run preview` | Vista previa de la compilación |
| `npm run lint` | Análisis estático con ESLint |

## Usuario de prueba

Con los datos iniciales de la API, puede ingresar con el usuario `admin` y la contraseña `1234`, solo para pruebas locales.

## Consideraciones para un entorno productivo

Esta solución responde al alcance de una prueba técnica. Antes de usarla en producción se recomienda:

- Leer la dirección de la API desde una variable de entorno de Vite (`import.meta.env`) en lugar de escribirla en el código.
- Autenticar con un token emitido por la API (por ejemplo, JWT) en lugar de guardar los datos del usuario en `localStorage`.
- Unificar las llamadas a la API en un solo cliente HTTP y centralizar el manejo de errores.
- Agregar pruebas automatizadas de componentes y flujos.

## Autoría

Desarrollado por Yuvania Castillo.
