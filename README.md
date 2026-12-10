# Firmeza.Client - Frontend SPA (Angular 22 Standalone)

Frontend SPA moderno desarrollado en **Angular 22 (Standalone Components + Signals + Tailwind CSS)** para la plataforma integral **Firmeza S.A.S.**, centralizando el portal comercial B2B para clientes y el panel de control administrativo.

---

## 🚀 Inicio Rápido (Ejecución Local)

### 1. Instalar dependencias
```bash
npm install
```

### 2. Iniciar la aplicación
```bash
npm start
```
* **Aplicación en el navegador:** `http://localhost:4200`
* **Conexión con Backend:** Configurada automáticamente hacia `http://localhost:5054/api` (definida en `src/environments/environment.ts`).

---

## 💡 Nota Arquitectónica: Panel Administrativo (`Firmeza.Admin`)
Por acuerdo arquitectónico documentado en los lineamientos técnicos del proyecto, el módulo administrativo base no se implementó en páginas monolíticas Razor (`.cshtml`), sino desacoplado dentro de esta misma SPA bajo la ruta protegida `/admin/*`:
* **Seguridad:** Rutas blindadas mediante `adminGuard` (requiere rol `Administrador` verificado en el token JWT).
* **Consumo:** Consume directamente la API RESTful .NET (`/api/Dashboard/metrics`, `/api/Products`, `/api/Customers`, `/api/Sales`, `/api/Rentals`, `/api/Excel`).

---

## 🧭 Estructura de Navegación y Rutas

### A. Portal Público / Cliente B2B
* `/materiales` — Catálogo comercial con búsqueda insensible a mayúsculas/tildes, chips por categoría, control de stock y botón para agregar al carrito.
* `/flota` — Directorio de maquinaria pesada, camiones y remolques disponibles en patio.
* `/cotizaciones` — Simulador en tiempo real de costos de alquiler por días con desglose de IVA (19%) y total.
* `/carrito` — Carrito de compras con cálculo dinámico en tiempo real (`POST /api/Sales/calculate`), formalización de pedido y descarga automática del **Recibo en PDF**.
* `/login` y `/registro` — Autenticación contra ASP.NET Core Identity con persistencia de JWT en `localStorage`.

### B. Panel Administrativo (`/admin/*`)
* `/admin/dashboard` — Métricas operacionales en vivo: total de materiales, clientes registrados, ventas del periodo y vehículos activos.
* `/admin/materiales` — Gestión integral de existencias, modal para creación/edición, filtros de stock bajo y exportación de catálogo a PDF.
* `/admin/alertas-stock` — Monitor centralizado de referencias críticas con inventario inferior o igual al stock mínimo (`p.stock <= p.minimumStock`).
* `/admin/flota` y `/admin/alquileres` — Gestión de contratos de alquiler, estados de maquinaria y prevención de solapamiento de fechas.
* `/admin/clientes` — Directorio empresarial con validación de tipo y número de documento.
* `/admin/ventas` — Historial de transacciones comerciales y descarga segura de comprobantes PDF con mitigación IDOR.
* `/admin/excel` — Módulo masivo para importación/exportación de archivos `.xlsx` normalizados en memoria.

---

## 🔑 Usuarios de Prueba

Los usuarios iniciales los crea la API (`Firmeza.API`) al arrancar. El correo y la contraseña del administrador se configuran allí con las variables `ADMIN_EMAIL` y `ADMIN_PASSWORD` del archivo `.env`; no se publican en este repositorio.

---

## 📦 Compilación para Producción
Para generar el bundle optimizado listo para distribución o contenedor Nginx:
```bash
npm run build
```
*(Los archivos compilados se generan en `dist/firmeza-web/browser/`).*
