# Manual Técnico: Sistema de Gestión y Automatización de Constancias (SGACT)

**Institución:** Facultad de Matemáticas — Universidad Autónoma de Yucatán (UADY)  
**Sistema:** Sistema de Gestión y Automatización de Constancias (SGACT)  
**Versión:** 1.0  
**Audiencia:** Desarrolladores, administradores de sistemas y personal de mantenimiento

---

## 1. Introducción y Stack Tecnológico

El presente documento describe la arquitectura, el modelo de datos, los contratos de la API REST, los mecanismos de autenticación, el motor de generación de constancias y los procedimientos de instalación, despliegue y mantenimiento del **Sistema de Gestión y Automatización de Constancias (SGACT)**.

### 1.1 Tecnologías y versiones

| Capa | Tecnología | Versión principal | Propósito |
| :--- | :--- | :--- | :--- |
| **Frontend** | React + TypeScript | React `^18.3.1`, TS `^5.5.3` | Interfaz de usuario SPA responsiva. |
| **Enrutamiento UI** | React Router DOM | `^6.26.0` | Navegación cliente por roles (`alumno` / `revisor`). |
| **Estilos UI** | Tailwind CSS + PostCSS | `^3.4.10` | Sistema de diseño institucional y responsive. |
| **Lienzo de firma** | `react-sketch-canvas` | `^8.0.0` | Captura interactiva de firma digital en PNG/Base64. |
| **Empaquetador UI** | Vite | `^5.4.1` | Servidor de desarrollo y build de producción. |
| **Backend** | Node.js + Express + TypeScript | Node `22-slim` (Docker), Express `^4.19.2`, TS `^5.5.2` | API REST, sesiones, validaciones y reglas de negocio. |
| **Sesiones y Cookies** | `express-session`, `cookie-parser` | `^1.19.0`, `^1.4.7` | Manejo de sesión autenticada y cookies firmadas. |
| **Generación de PDF** | Handlebars + `html-pdf-node` + Chromium | `html-pdf-node ^1.0.8` | Compilación de plantillas `.hbs` y renderizado a PDF vía Puppeteer/Chromium. |
| **Vista previa PNG** | `pdf-to-png-converter` | `4.3.0` | Conversión de la página 1 del PDF a imagen PNG Base64 para el revisor. |
| **Base de Datos** | MariaDB + conector `mariadb` | MariaDB `11.4`, driver `^3.5.4` | Almacenamiento relacional y pool de conexiones. |
| **Contenedores** | Docker + Docker Compose | Multi-servicio | Orquestación aislada de `database`, `backend` y `frontend`. |

---

## 2. Arquitectura del Sistema

SGACT implementa una **arquitectura por capas desacoplada** compuesta por tres servicios independientes orquestados mediante `docker-compose.yml`:

![Arquitectura del sistema SGACT](../docs_out/DiagramaArquitectura.svg)

### 2.1 Separación de responsabilidades en el Backend

* **Rutas (`src/routes/`):** definen los endpoints HTTP y encadenan middlewares.
* **Middlewares (`src/middlewares/`):** verifican autenticación (`verificarAuth`), rol revisor (`verificarRevisor`) y permisos por petición (`verificarPermisoPeticion`).
* **Controladores (`src/controllers/`):** validan entradas, invocan modelos/servicios y construyen respuestas HTTP.
* **Validadores (`src/validators/`):** reglas de negocio reutilizables (por ejemplo, `pago.validator.ts` con algoritmo de Luhn, CLABE y teléfono).
* **Modelos (`src/models/`):** encapsulan consultas SQL contra MariaDB mediante el pool definido en `src/config/dbConnection.ts`.
* **Servicios (`src/services/`):** lógica de generación de documentos (`generarPDF.ts`) y gestión de caché de constancias (`obtenerConstancia.ts`).

### 2.2 Estructura de directorios del repositorio

```text
SGACT/
├── backend/
│   ├── src/
│   │   ├── config/          # Conexión MariaDB y rutas de disco (firmas, documents)
│   │   ├── controllers/     # Controladores REST (login, peticion, pasarela, documento, etc.)
│   │   ├── firmas/          # Firmas dibujadas ad-hoc por trámite (incluye firma_seed.svg)
│   │   ├── firmas_preconfiguradas/  # Firmas guardadas en perfil de revisores
│   │   ├── interfaces/      # Tipos TypeScript de dominio y constantes de estado
│   │   ├── middlewares/     # verificarAuth, verificarRevisor, verificarPermisoPeticion
│   │   ├── models/          # Acceso a datos (usuario, peticionTramite, pago, etc.)
│   │   ├── routes/          # Definición de routers Express
│   │   ├── services/        # generarPDF.ts y obtenerConstancia.ts
│   │   ├── templates/       # Plantilla oficial constancia.hbs y escudo-uady.png
│   │   ├── types/           # Extensión de tipos express-session.d.ts
│   │   ├── validators/      # pago.validator.ts
│   │   └── index.ts         # Punto de entrada del servidor Express
│   ├── test/                # Pruebas funcionales de generación y descarga de PDF
│   ├── Dockerfile
│   ├── package.json
│   └── tsconfig.json
├── database/
│   ├── Dockerfile           # Imagen mariadb:11.4 con init.sql y seed.sql
│   ├── init.sql             # Definición DDL de las 9 tablas relacionales
│   └── seed.sql             # Datos de prueba iniciales
├── frontend/
│   ├── public/              # Recursos estáticos (escudo-uady.png, escudo-uady-blanco.png)
│   ├── src/
│   │   ├── api/             # Cliente HTTP por dominio (apiConnection, usuario, peticiones, etc.)
│   │   ├── components/      # Componentes UI (Alert, Badge, Button, Card, Modal) y trámites
│   │   ├── hooks/           # useProcedimiento.ts
│   │   ├── pages/           # Vistas: login, dashboard, alumno/* y revisor/*
│   │   ├── utils/           # validacionPago.ts
│   │   ├── App.tsx          # Árbol de rutas React Router
│   │   └── main.tsx
│   ├── Dockerfile
│   ├── package.json
│   ├── tailwind.config.ts
│   └── vite.config.ts
├── docs/                    # Documentación fuente en Markdown y Mermaid
├── docs_out/                # Documentos exportados a PDF y SVG
├── tools/
│   └── export_docs.py       # Script Python para exportar docs/ -> docs_out/
├── docker-compose.yml
└── README.md
```

---

## 3. Modelo de Base de Datos

La base de datos relacional corre sobre **MariaDB 11.4** (`app_db`) y se inicializa automáticamente al construir el contenedor mediante `/docker-entrypoint-initdb.d/01-init.sql` y `02-seed.sql`. El diagrama entidad-relación completo se encuentra en `docs/DiagramaER.mmd`.

### 3.1 Descripción de tablas (`database/init.sql`)

| Tabla | Llave primaria | Llaves foráneas | Propósito |
| :--- | :--- | :--- | :--- |
| `roles` | `id` | — | Catálogo de roles (`Alumno`, `Revisor`). |
| `carreras` | `id` | — | Catálogo de licenciaturas de la Facultad de Matemáticas. |
| `usuarios` | `id` | `rol_id` → `roles(id)`, `carrera_id` → `carreras(id)` | Datos de alumnos y revisores, credenciales y `login_cookie` activa. |
| `procedimientos` | `id` | — | Catálogo de trámites, costo, vigencia en meses y `archivo_plantilla` (`.hbs`). |
| `firmas_revisores` | `id` | `revisor_id` → `usuarios(id)` | Registro de firmas digitales (nombre de archivo y bandera `preconfigurada`). |
| `peticiones_tramite` | `id` | `alumno_id` → `usuarios(id)`, `procedimiento_id` → `procedimientos(id)`, `firma_id` → `firmas_revisores(id)` | Solicitudes de trámite, fecha de solicitud, estado actual y firma asociada. |
| `pagos` | `id` | `peticion_id` → `peticiones_tramite(id)` | Registro de pagos (método, monto, estado de pago y fecha). |
| `historial_estados` | `id` | `peticion_id` → `peticiones_tramite(id)` | Bitácora de transiciones (`estado_anterior`, `estado_nuevo`, `fecha`). |
| `cache_documentos` | — | `tramite_id` → `peticiones_tramite(id)` | Asociación entre un trámite finalizado y su PDF cacheado en disco. |

### 3.2 Estados válidos de `peticiones_tramite`

1. `En confirmación de pago`
2. `En trámite`
3. `Finalizado`
4. `Archivado`

---

## 4. Especificación de la API REST (Backend)

El servidor escucha por defecto en el puerto `3000`, con CORS habilitado para `FRONTEND_URL` (`http://localhost:5173`) con `credentials: true` y límite de payload JSON de `5mb` (necesario para recibir imágenes de firma en Base64).

### 4.1 Autenticación y gestión de sesiones

* Se combina `express-session` (`httpOnly: true`, `sameSite: 'lax'`, `maxAge: 3600000` ms = 1 hora) con una cookie firmada `login_cookie` almacenada también en la columna `usuarios.login_cookie`.
* El middleware `verificarAuth` valida que `req.session.usuarioId` exista y que `req.signedCookies.login_cookie` coincida con el valor en base de datos.
* El middleware `verificarRevisor` verifica que `req.session.rol` corresponda a `Revisor`.

### 4.2 Catálogo de endpoints

#### Autenticación (`/api/auth`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Público | Recibe `{ correo, password }`. Crea sesión y emite `login_cookie` firmada. Retorna `200`, `400` o `401`. |
| `GET` | `/api/auth/logout` | Autenticado | Invalida `login_cookie` en BD y limpia la cookie del navegador. Retorna `200` o `403`. |

#### Usuarios (`/api/usuario`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/usuario/` | `verificarAuth` | Retorna los datos del usuario autenticado (nombre, correo, matrícula, carrera, rol). |
| `POST` | `/api/usuario/` | `verificarAuth` + Revisor | Recibe `{ userID }` y retorna la información de otro usuario. |

#### Procedimientos (`/api/procedimientos`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/procedimientos/` | Público | Lista todos los procedimientos disponibles en el catálogo. |
| `GET` | `/api/procedimientos/:id` | Público | Obtiene el detalle de un procedimiento por ID (`200`, `400`, `404`). |

#### Pasarela de pago (`/api/pasarela`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/pasarela/confirmar` | `verificarAuth` + Alumno | Recibe `{ procedimiento_id, metodo_pago, datos_pago }`. Valida los datos mediante `validarDatosPago`, crea la petición en estado `En confirmación de pago` y registra el pago. Retorna `201` con `{ peticion_id, pago_id, estado, monto }`. |

#### Peticiones de trámite, vista previa y descarga (`/api/peticiones`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/peticiones/` | Sesión activa | Si es **Revisor**, retorna peticiones `En trámite`; si es **Alumno**, retorna todas sus peticiones propias. |
| `GET` | `/api/peticiones/:id` | Sesión activa | Retorna el detalle de una petición (el alumno solo puede consultar las propias). |
| `POST` | `/api/peticiones/` | Sesión activa | Crea una petición de trámite (`{ procedimiento_id }` y `alumno_id` si es Revisor). |
| `PUT` | `/api/peticiones/` | Revisor | Actualiza el estado de una petición (`{ peticion_id, estado_nuevo }`). |
| `PUT` | `/api/peticiones/:id/estado` | Revisor | Actualiza el estado y opcionalmente asocia `firma_id` (`{ estado_nuevo, firma_id }`). |
| `POST` | `/api/peticiones/:id/preview` | Sesión activa | Recibe `{ firmaBase64 }`. Genera PDF temporal, convierte la página 1 a PNG y retorna `{ imagen, alumno }`. Limpia archivos temporales de `./tmp`. |
| `GET` | `/api/peticiones/:id/documento` | `verificarAuth` | Descarga `constancia-<id>.pdf`. Valida pertenencia (o rol Revisor), estado `Finalizado` (`409` si no ha finalizado, `410` si está `Archivado`) y existencia de firma. |

#### Historial de estados (`/api/historial`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/historial/` | Revisor | Retorna el historial global de transiciones de estado con detalle de alumno y trámite. |
| `GET` | `/api/historial/alumno/:alumno_id?` | Sesión activa | Retorna el historial de un alumno (propio si es Alumno, o por parámetro si es Revisor). |
| `GET` | `/api/historial/:peticion_id` | Sesión activa | Retorna las transiciones registradas para una petición específica. |
| `POST` | `/api/historial/` | Revisor | Registra un nuevo cambio en `historial_estados` (`{ peticion_id, estado_nuevo }`). |

#### Firmas de revisores (`/api/firmas`)

| Método | Ruta | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/firmas/preconfiguradas` | `verificarAuth` + `verificarRevisor` | Lista las firmas preconfiguradas del revisor autenticado enriquecidas con `imagenBase64`. |
| `POST` | `/api/firmas/preconfiguradas` | `verificarAuth` + `verificarRevisor` | Guarda una firma PNG en `FIRMAS_PRECONFIGURADAS_DIR` y la registra con `preconfigurada = true`. |
| `POST` | `/api/firmas/` | `verificarAuth` + `verificarRevisor` | Guarda una firma PNG de un solo uso en `FIRMAS_DIR` y la registra con `preconfigurada = false`. |

---

## 5. Motor de Generación y Caché de Constancias

1. **Plantilla oficial:** `backend/src/templates/constancia.hbs` utiliza sintaxis Handlebars e inyecta `nombreCompleto`, `matricula`, `carrera`, `fechaActual`, `revisorNombre`, `firmaImagen` (Data URI Base64) y `escudoBase64`.
2. **Renderizado PDF (`services/generarPDF.ts`):** compila el HTML y lo convierte a PDF tamaño `Letter` (`printBackground: true`, márgenes `0px`) usando `html-pdf-node` respaldado por Chromium (`/usr/bin/chromium` en Docker).
3. **Caché de documentos (`services/obtenerConstancia.ts`):**
   * Al descargar por primera vez una constancia en estado `Finalizado`, se consulta la fecha real del cambio a `Finalizado` en `historial_estados` para fijar la `fechaEmision`.
   * El PDF se guarda en `DOCUMENTOS_DIR` (`./documents/constancia_<id>.pdf`) y se registra en `cache_documentos`.
   * Descargas posteriores reutilizan el archivo en caché, garantizando inmutabilidad del documento y menor carga sobre Chromium.
4. **Previsualización (`controllers/preview.controller.ts`):** genera un PDF temporal en `./tmp`, extrae la primera página en PNG mediante `pdf-to-png-converter`, la envía como Data URI Base64 y elimina inmediatamente los archivos temporales.

---

## 6. Arquitectura del Frontend

### 6.1 Mapa de rutas (`frontend/src/App.tsx`)

| Ruta | Componente | Acceso |
| :--- | :--- | :--- |
| `/` | `pages/login.tsx` | Público |
| `/dashboard` | `pages/dashboard.tsx` | Sesión activa (redirige según rol) |
| `/dashboard/alumno/catalogo` | `pages/alumno/catalogo.tsx` | Alumno |
| `/dashboard/alumno/pasarela/:procedimientoId` | `pages/alumno/pasarelaResumen.tsx` | Alumno |
| `/dashboard/alumno/pasarela/:procedimientoId/pago` | `pages/alumno/pasarelaPago.tsx` | Alumno |
| `/dashboard/alumno/historial` | `pages/alumno/historial.tsx` | Alumno |
| `/dashboard/revisor/bandeja` | `pages/revisor/bandeja.tsx` | Revisor |
| `/dashboard/revisor/bandeja/:peticionId` | `pages/revisor/peticion.tsx` | Revisor |
| `/dashboard/revisor/historial` | `pages/revisor/historial.tsx` | Revisor |

### 6.2 Comunicación con la API

* La URL base se configura con `VITE_API_URL` (por defecto `http://localhost:3000`) en `frontend/src/api/apiConnection.ts`.
* Todas las peticiones autenticadas envían `credentials: 'include'` para transportar la cookie de sesión y `login_cookie`.
* La validación de formularios de pago se ejecuta en cliente (`frontend/src/utils/validacionPago.ts`) y se replica estrictamente en servidor (`backend/src/validators/pago.validator.ts`).

---

## 7. Instalación, Configuración y Despliegue

### 7.1 Despliegue recomendado con Docker Compose

**Requisitos previos:** Docker Engine y Docker Compose v2+.

1. Clonar el repositorio y ubicarse en la raíz del proyecto:
   ```bash
   git clone <url-del-repositorio>
   cd SGACT
   ```
2. Construir y levantar los tres servicios (`sgact_database`, `sgact_backend`, `sgact_frontend`):
   ```bash
   docker compose up --build
   ```
3. Verificar disponibilidad:
   * Frontend: `http://localhost:5173`
   * Backend API: `http://localhost:3000`
   * MariaDB: `localhost:3306`

Para detener los servicios conservando datos: `docker compose down`.  
Para reiniciar completamente la base de datos (eliminando el volumen `mariadb_data`): `docker compose down -v`.

### 7.2 Variables de entorno

| Servicio | Variable | Valor por defecto (`docker-compose.yml`) | Descripción |
| :--- | :--- | :--- | :--- |
| `database` | `MYSQL_ROOT_PASSWORD` | `rootpassword` | Contraseña del usuario root de MariaDB. |
| `database` | `MYSQL_DATABASE` | `app_db` | Nombre de la base de datos. |
| `database` | `MYSQL_USER` | `app_user` | Usuario de aplicación. |
| `database` | `MYSQL_PASSWORD` | `app_password` | Contraseña del usuario de aplicación. |
| `backend` | `PORT` | `3000` | Puerto HTTP del servidor Express. |
| `backend` | `DB_HOST` | `database` | Host de MariaDB (`localhost` en ejecución local sin Docker). |
| `backend` | `DB_USER` / `DB_PASSWORD` / `DB_NAME` | `app_user` / `app_password` / `app_db` | Credenciales del pool de MariaDB. |
| `backend` | `COOKIE_SECRET` | `app_cookie_secret` | Secreto para firmar `login_cookie`. |
| `backend` | `SESSION_SECRET` | `app_session_secret` | Secreto de `express-session`. |
| `backend` | `FRONTEND_URL` | `http://localhost:5173` | Origen permitido por CORS. |
| `backend` | `PUPPETEER_EXECUTABLE_PATH` | `/usr/bin/chromium` | Ruta al binario de Chromium dentro del contenedor. |
| `frontend` | `VITE_API_URL` | `http://localhost:3000` | URL base del backend consumida por Vite/React. |

### 7.3 Ejecución local en modo desarrollo (sin Docker para app)

**Requisitos previos:** Node.js 20+ (Frontend) / 22+ (Backend), MariaDB 11.4 en ejecución con `database/init.sql` y `database/seed.sql` cargados, y Chromium disponible para `html-pdf-node`.

1. **Backend:**
   ```bash
   cd backend
   npm install
   # Crear archivo .env con PORT, DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, COOKIE_SECRET, SESSION_SECRET, FRONTEND_URL
   npm run dev
   ```
2. **Frontend (en otra terminal):**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

---

## 8. Pruebas, Compilación y Exportación de Documentación

### 8.1 Scripts disponibles

| Módulo | Comando | Propósito |
| :--- | :--- | :--- |
| `backend` | `npm run build` | Compila TypeScript a `backend/dist/`. |
| `backend` | `npm run test:pdf` | Ejecuta `test/generarPDF.test.ts` para validar el renderizado de constancias. |
| `backend` | `npm run test:documento` | Ejecuta `test/descargarDocumento.test.ts` para validar descarga y caché. |
| `frontend` | `npm run build` | Verifica tipos (`tsc -b`) y construye el bundle de producción con Vite. |
| `frontend` | `npm run lint` | Ejecuta ESLint sobre el código fuente del frontend. |

### 8.2 Exportación de manuales a PDF

El repositorio incluye `tools/export_docs.py` (requiere Python 3 y las librerías `markdown`, `xhtml2pdf`, `requests`):

```bash
python tools/export_docs.py -i docs -o docs_out
```

---

## 9. Mantenimiento y Consideraciones de Seguridad

* **Respaldo de datos:** respaldar periódicamente la base de datos MariaDB (`mariadb-dump`) junto con las carpetas `backend/src/firmas/`, `backend/src/firmas_preconfiguradas/` y `backend/documents/` (o sus equivalentes montados en producción).
* **Almacenamiento en contenedores:** actualmente solo MariaDB cuenta con un volumen persistente (`mariadb_data`) en `docker-compose.yml`. Para despliegue en producción se recomienda montar volúmenes persistentes para las carpetas de firmas y documentos generados.
* **Endurecimiento para producción:**
  1. Reemplazar contraseñas en texto plano del entorno de pruebas por hashing seguro (por ejemplo, `bcrypt` o `argon2`) conforme al requisito **RNF-06**.
  2. Sustituir secretos por valores aleatorios gestionados fuera del repositorio y habilitar `cookie.secure: true` detrás de HTTPS/proxy inverso.
  3. Programar la tarea periódica (cron o evento de MariaDB) que transicione a `Archivado` y depure archivos PDF de constancias con más de 6 meses de vigencia (**RF-12 / CU-08**).
