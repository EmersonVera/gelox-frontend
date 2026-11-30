# 🍦 GELOX — Frontend

> Plataforma SaaS multi-distribuidora para la gestión de distribuidoras de helados. La distribuidora piloto es **Mágico Sabor**.

GELOX centraliza la operación diaria de cada distribuidora: inventario y catálogo multimarca, proveedores y pedidos, recomendación de compras, ventas por ventanilla y rurales, planillas, crédito y liquidación de comerciantes, reportes exportables, asistente de voz y una landing pública por distribuidora. El equipo RESET administra la plataforma como Superadministrador (distribuidoras, planes y cuotas, panel consolidado y auditoría). Este repositorio contiene **solo el frontend**; el backend está en `gelox-backend`.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=black)

---

## 📋 Tabla de contenidos

1. [Stack tecnológico](#-stack-tecnológico)
2. [Arquitectura y organización](#-arquitectura-y-organización)
3. [Módulos del sistema](#-módulos-del-sistema)
4. [Roles y acceso](#-roles-y-acceso)
5. [Variables de entorno](#-variables-de-entorno)
6. [Instalación y ejecución local](#-instalación-y-ejecución-local)
7. [Estructura de carpetas](#-estructura-de-carpetas)
8. [Conexión con el backend](#-conexión-con-el-backend)
9. [Despliegue](#-despliegue)
10. [Equipo de desarrollo](#-equipo-de-desarrollo)

---

## 🛠️ Stack tecnológico

| Tecnología | Versión | Uso |
|---|---|---|
| **React** | 19 | Biblioteca principal de UI |
| **Vite** | 8 | Bundler y servidor de desarrollo |
| **React Router DOM** | 7 | Rutas anidadas y protegidas por rol |
| **Firebase SDK** | 12 | Autenticación de usuarios |
| **Axios** | 1.16 | Cliente HTTP con interceptor de token |
| **Recharts** | 3 | Gráficas de reportes, dashboard y panel de la plataforma |
| **React Hook Form** + **Yup** | 7 / 1 | Formularios y validación |
| **Tailwind CSS** | 4 | Estilos utilitarios |
| **Web Speech API** | — | Reconocimiento y síntesis de voz del asistente (navegador) |
| **pnpm** | — | Gestor de paquetes (`pnpm-lock.yaml`; también funciona con npm) |

---

## 🏗️ Arquitectura y organización

### Autenticación

1. El usuario inicia sesión en `/login` con correo y contraseña (Firebase Authentication).
2. `AuthContext` guarda el usuario, el token y el perfil (rol y distribuidora).
3. El interceptor de Axios (`src/api/axiosConfig.js`) envía el token en cada petición.
4. Si la distribuidora del usuario está suspendida o inactiva, el backend responde 403 y la app muestra `/distribuidora-bloqueada` con el contacto de soporte.

**Cierre de sesión automático:** a los **30 minutos** sin actividad, o al volver después de tener la pestaña cerrada más de **24 horas**.

### Control de acceso por rol

`ProtectedRoute` (`src/routes/ProtectedRoute.jsx`) recibe los roles permitidos (`rolesPermitidos`):

```
¿Cargando autenticación? → Spinner
¿Sin usuario?           → /login
¿Rol no permitido?      → /no-autorizado
✅ Correcto             → Renderiza la página
```

### Organización de rutas (`src/routes/AppRouter.jsx`)

- **Públicas:** `/login`, `/recuperar-contrasena`, `/restablecer-contrasena`, `/landing`, `/tienda/:subdominio`, `/distribuidora-bloqueada`
- **Superadministrador:** `/plataforma/*`
- **Gerente:** `/dashboard/gerente`, `/usuarios`, `/reportes`, `/cierres-caja`, `/ajustes/identidad`, `/ajustes/liquidacion`
- **Gerente e Inventarios:** `/inventarios/*`
- **Gerente y Ventas:** `/ventas/*`

### Mensajes de error compartidos

`src/utils/errores.js` traduce los errores del backend. Por ejemplo, el 409 de cuota del plan se muestra como «Cuota del plan alcanzada: usuarios (3 de 3). Contacta al Superadministrador para cambiar de plan.»

---

## 📦 Módulos del sistema

### 🔐 Autenticación
**Rutas:** `/login`, `/recuperar-contrasena`, `/restablecer-contrasena` · **Roles:** público

Inicio de sesión con Firebase, envío del enlace de recuperación y restablecimiento de la contraseña.

### 🎙️ Asistente de voz
**Disponible en:** la barra superior de las pantallas de una distribuidora · **Roles:** Gerente, Inventarios y Ventas

Se activa con «Hola GELOX» o con el botón del micrófono. Permite vender por ventanilla y rural, consultar inventario e indicadores, hacer el cierre del día, crear y modificar pedidos y consultar o decidir la recomendación de compras. Muestra un resumen antes de confirmar. Si el backend avisa que se agotó la cuota de IA, el aviso aparece encima de la respuesta y el asistente sigue funcionando.

### 📊 Dashboard gerencial
**Ruta:** `/dashboard/gerente` · **Roles:** Gerente

KPIs, inversión vs. ingresos, ventas por canal, top 5 comerciantes y actividad reciente.

### 👥 Usuarios internos
**Rutas:** `/usuarios`, `/usuarios/nuevo`, `/usuarios/:id/editar` · **Roles:** Gerente

Crear, editar, deshabilitar y habilitar los usuarios de la propia distribuidora, sujeto a la cuota de usuarios del plan.

### 🎨 Identidad visual
**Ruta:** `/ajustes/identidad` · **Roles:** Gerente

Logotipo, favicon, nombre comercial y colores de la distribuidora, con vista previa en la interfaz, planillas, comprobantes y reportes.

### 💳 Liquidación y crédito
**Ruta:** `/ajustes/liquidacion` · **Roles:** Gerente

Política de crédito por defecto (cupo, plazo y «Bloquear nuevos despachos» o «Permitir despacho con alerta») y esquema de liquidación de comerciantes (margen por producto, comisión porcentual o tarifa fija) con vista previa del cálculo.

### ⚙️ Ajustes de perfil
**Rutas:** `/ajustes`, `/inventarios/ajustes`, `/ventas/ajustes`, `/plataforma/ajustes` · **Roles:** todos

Foto, nombre, correo, teléfono y cambio de contraseña.

### 🛒 Catálogo multimarca
**Ruta:** `/inventarios/catalogo` · **Roles:** Gerente, Inventarios

Productos con SKU propio, código del proveedor, marca, proveedor (solo activos), categoría propia (se puede crear desde el formulario), unidad de compra, factor de conversión y unidad de venta. Filtros por categoría y proveedor.

### 🏭 Proveedores
**Ruta:** `/inventarios/proveedores` · **Roles:** Gerente, Inventarios

Registro, edición, activación y desactivación de proveedores con NIT, contacto, tiempo de entrega (días hábiles) y monto mínimo, más indicadores de proveedores activos y entrega promedio.

### 📤 Plantillas de exportación
**Ruta:** `/inventarios/plantillas` · **Roles:** Gerente, Inventarios

Formato del archivo de pedido de cada proveedor: modo «Generar filas» o «Rellenar catálogo», columnas, encabezados, nombre del archivo y códigos de homologación, con vista previa.

### 📦 Inventario, pedidos y entradas
**Rutas:** `/inventarios/gestion`, `/inventarios/generar-pedido`, `/inventarios/reporte-pedido`, `/inventarios/pedidos/:id`, `/inventarios/entrada`, `/inventarios/merma` · **Roles:** Gerente, Inventarios

Stock con alertas de bajo stock; pedido por proveedor (solo sus productos, cantidades sugeridas por stock mínimo, entrega estimada y aviso de monto mínimo sin bloquear); descarga del archivo con la plantilla del proveedor; entrada de mercancía comparada con lo pedido; registro de mermas.

### 🧠 Recomendación de compras
**Rutas:** `/inventarios/recomendaciones`, `/inventarios/recomendaciones/historial` · **Roles:** Gerente, Inventarios

Calcula qué pedir con el presupuesto disponible, permite aprobar, modificar o rechazar cada producto y genera un pedido por proveedor. Incluye historial y métricas.

### 🧾 Ventas por ventanilla y pedidos rurales
**Rutas:** `/ventas/pedidos-ventanilla`, `/ventas/pedidos-rurales` · **Roles:** Gerente, Ventas

Punto de venta con carrito y subtotal en tiempo real; pedidos rurales con cajas y unidades sueltas, clientes recurrentes y costo de envío.

### 🏪 Comerciantes, planilla y crédito
**Rutas:** `/ventas/comerciantes`, `/ventas/comerciantes/:id/informacion`, `/ventas/comerciantes/:id/credito`, `/ventas/comerciantes/:id/planilla-hoy`, `/ventas/planilla/:id` · **Roles:** Gerente, Ventas

- **Mis Comerciantes:** listado, creación, edición y activación (sujeto a la cuota de comerciantes).
- **Crédito del comerciante:** deuda actual, cupo disponible, planillas vencidas, excepción de crédito («Usar política por defecto» o «Personalizar»), abonos y prórroga de la fecha límite. Solo el Gerente modifica; Ventas consulta.
- **Planilla del día:** despacho, devoluciones y liquidación con el esquema vigente y el efectivo recibido. Si el crédito lo impide, muestra «Despacho bloqueado»; con la política de alerta, «Despacho registrado con alerta de crédito». La planilla liquidada queda cerrada.

### 💰 Reportes
**Rutas:** `/reportes`, `/reportes/ventas-dia`, `/ventas/reportes`, `/cierres-caja`, `/cierres-caja/:id`

- **Análisis de rentabilidad** (Gerente): inversión, ingresos, utilidad y margen por período y por canal. Exporta a Excel o PDF con la identidad de la distribuidora y las secciones marcadas (Resumen, Inversión vs ingresos, Rentabilidad por canal y Top 5 comerciantes); no deja exportar sin sección o con un rango invertido.
- **Reporte diario de ventas** (Gerente y Ventas) y **cierre de caja** (Gerente).

### 🌐 Landing pública
**Rutas:** `/tienda/:subdominio` (y `/landing`) · **Roles:** público

Landing de cada distribuidora con su identidad, catálogo por categoría, ubicación, horario y botón de WhatsApp. Una distribuidora suspendida, inactiva o inexistente no muestra landing.

### 🛰️ Plataforma (Superadministrador)
**Rutas:** `/plataforma/panel`, `/plataforma/distribuidoras`, `/plataforma/distribuidoras/nueva`, `/plataforma/distribuidoras/:id`, `/plataforma/planes`, `/plataforma/auditoria`

- **Panel:** distribuidoras por estado, usuarios, ventas, almacenamiento y uso de IA por período, con el consumo de cuotas de cada distribuidora (en ámbar desde el 80 %).
- **Distribuidoras:** registro con plan y gerente titular, detalle con consumo, cambio de estado (prueba, activo, suspendido, inactivo), asignación de plan con motivo y reenvío del acceso.
- **Planes:** planes de suscripción con precio y cuotas (usuarios, productos, comerciantes, almacenamiento y llamadas de IA; vacío = sin límite).
- **Auditoría:** log global con filtros por distribuidora, usuario, acción y fechas.

---

## 🔐 Roles y acceso

| Módulo | Superadmin | Gerente | Inventarios | Ventas |
|---|:---:|:---:|:---:|:---:|
| Plataforma (panel, distribuidoras, planes, auditoría) | ✅ | ❌ | ❌ | ❌ |
| Dashboard, usuarios, reportes y cierres de caja | ❌ | ✅ | ❌ | ❌ |
| Identidad visual, liquidación y crédito por defecto | ❌ | ✅ | ❌ | ❌ |
| Catálogo, proveedores, plantillas e inventario | ❌ | ✅ | ✅ | ❌ |
| Pedidos, entradas, mermas y recomendaciones | ❌ | ✅ | ✅ | ❌ |
| Ventas, comerciantes, crédito del comerciante y planillas | ❌ | ✅ | ❌ | ✅ |
| Reporte diario de ventas | ❌ | ✅ | ❌ | ✅ |
| Asistente de voz | ❌ | ✅ | ✅ | ✅ |
| Ajustes de perfil | ✅ | ✅ | ✅ | ✅ |
| Landing pública | Público | Público | Público | Público |

---

## 🔑 Variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
# URL base del backend
VITE_API_BASE_URL=https://gelox-backend.onrender.com

# Firebase
VITE_FIREBASE_API_KEY=tu_api_key
VITE_FIREBASE_AUTH_DOMAIN=tu_proyecto.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=tu_proyecto_id
VITE_FIREBASE_STORAGE_BUCKET=tu_proyecto.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=tu_sender_id
VITE_FIREBASE_APP_ID=tu_app_id
```

### Datos simulados (solo desarrollo)

Cada módulo puede trabajar con datos simulados sin backend. Se activan solo con el valor `true`; sin la variable se usa el backend real. **No las configures en producción.**

| Variable | Módulo |
|---|---|
| `VITE_USAR_MOCK_IT2` | Plataforma, distribuidoras e identidad (en desarrollo también intercepta las peticiones de Axios) |
| `VITE_USAR_MOCK_IT3` | Proveedores y catálogo multimarca |
| `VITE_USAR_MOCK_CREDITO` | Crédito y liquidación |
| `VITE_USAR_MOCK_EXPORTACION` | Plantillas y exportación de reportes |
| `VITE_USAR_MOCK_USUARIOS` | Usuarios internos |
| `VITE_USAR_MOCK_VOZ` | Asistente de voz |
| `VITE_MOCK_CIERRE` | Cierre de caja |

También existe `mock-server.js` (`node mock-server.js`), un servidor que simula endpoints del backend.

> Todas las variables llevan el prefijo `VITE_` para que Vite las exponga al cliente.

---

## 🚀 Instalación y ejecución local

### Prerrequisitos

- Node.js 20.19 o superior (lo exige Vite 8)
- pnpm (recomendado) o npm
- `gelox-backend` accesible en la URL de `VITE_API_BASE_URL`

### Pasos

```bash
git clone https://github.com/EmersonVera/gelox-frontend.git
cd gelox-frontend
pnpm install          # o: npm install
# crea .env con las variables de la sección anterior
pnpm dev              # o: npm run dev
```

La aplicación queda en `http://localhost:5173`.

### Scripts

```bash
pnpm dev       # Servidor de desarrollo
pnpm build     # Build de producción en /dist
pnpm preview   # Previsualiza el build
pnpm lint      # ESLint
```

---

## 🗂️ Estructura de carpetas

```
src/
├── api/axiosConfig.js     # Axios con interceptor de token (y mocks de IT2 en desarrollo)
├── assets/                # Imágenes y logo
├── auth/firebase.js       # Inicialización de Firebase
├── components/
│   ├── administrador/     # Sidebar del Gerente
│   ├── catalogo/          # Formulario de producto y campos multimarca
│   ├── comerciantes/      # Formulario y sidebar de comerciantes
│   ├── dashboard/         # KPIs, gráficos y feed
│   ├── inventarios/       # Proveedores, cantidades y sidebar
│   ├── landing/           # Secciones de la landing pública
│   ├── plataforma/        # Planes, consumo de cuotas, auditoría y sidebar del Superadministrador
│   ├── reportes/          # Tablas de reportes
│   ├── ui/                # Componentes reutilizables
│   ├── ventas/            # Crédito del comerciante, prórroga y sidebar de ventas
│   ├── voz/               # Asistente de voz (micrófono, panel y vistas de respuesta)
│   ├── EncabezadoDocumento.jsx  # Encabezado con la identidad de la distribuidora
│   └── Navbar.jsx · Sidebar.jsx · AppLayout.jsx
├── context/AuthContext.jsx  # Sesión, rol y distribuidora
├── hooks/
├── mocks/
├── pages/
│   ├── administrador/     # Dashboard, usuarios, reportes, identidad, liquidación, cierres
│   ├── components/        # Páginas compartidas (Ajustes)
│   ├── inventarios/       # Catálogo, proveedores, plantillas, pedidos, recomendaciones…
│   ├── plataforma/        # Panel, distribuidoras, planes y auditoría
│   ├── ventas/            # Ventas, comerciantes, crédito y planillas
│   └── LandingPage.jsx · Login.jsx · …
├── routes/                # AppRouter y ProtectedRoute
├── services/              # Llamadas a la API por módulo (y mocks/)
├── utils/errores.js       # Mensajes de error del backend (cuotas, duplicados…)
├── App.jsx
├── index.css
└── main.jsx
```

---

## 🔌 Conexión con el backend

- **URL base:** `VITE_API_BASE_URL`. En desarrollo, Vite tiene un proxy que redirige `/api` a `https://gelox-backend.onrender.com` para evitar problemas de CORS.
- **Token:** el interceptor de Axios pide a Firebase un token vigente (`user.getIdToken()`) en cada petición y lo envía en `Authorization: Bearer <token>`. Firebase renueva el token, que vence cada 60 minutos, sin que el usuario lo note.
- **Archivos:** en las peticiones `multipart/form-data` (fotos, imágenes de productos, logotipo) el interceptor quita el `Content-Type` para que el navegador ponga el `boundary`. El backend admite archivos de hasta 5 MB y además aplica la cuota de almacenamiento del plan.

---

## ☁️ Despliegue

Se despliega en **Render** como Static Site desde la rama principal: comando de build `npm run build` (o `pnpm build`) y directorio publicado `dist`.

- Frontend: `https://gelox-frontend.onrender.com`
- Backend: `https://gelox-backend.onrender.com`

---

## 👨‍💻 Equipo de desarrollo

| Nombre | Rol |
|---|---|
| Jesus Gabriel Torres Daza | Gerente del Proyecto, Líder de QA, Desarrollador Full Stack, Analista de Sistemas |
| Zharick Nicole Hernandez Arevalo | Líder Tecnológico, Coordinador Backend, Desarrollador Full Stack, Arquitecto de Software |
| Emerson Amir Vera Gonzalez | Coordinador Frontend, Desarrollador Full Stack, Diseñador UX/UI |
| Jose Luis Jimenez Bayona | Desarrollador Full Stack, Diseñador de Bases de Datos (DBA) |
| Daniela Garcia Peñaranda | Desarrollador Frontend, Diseñador de Bases de Datos (DBA) |
| Angie Nikol Ortiz Amaya | Desarrollador Frontend, Tester |
| Alejandro Ovallos Torrado | Desarrollador Backend, Tester |
| Israel Bulla Rey | Desarrollador Frontend, Tester |
