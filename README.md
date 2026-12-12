# GesTock — Sistema Inteligente de Gestión de Inventarios & POS Offline-First

Plataforma de gestión comercial, control de inventario y punto de venta para el comercio de barrio en Chile, con arquitectura **dual (nube PostgreSQL y caja local SQLite)**: cada caja vende sin internet y sincroniza con la nube cuando hay conexión. Se entrega como aplicación de escritorio para Windows.

Cumple con las normativas del **Servicio de Impuestos Internos (SII)**, la **Ley de Redondeo (Ley N° 20.956)**, la **Ley de Bolsas Reutilizables (Ley N° 21.100)** y la **Resolución Exenta N° 176**.

---

## Descarga del instalador

La aplicación de escritorio para Windows se descarga desde las publicaciones del repositorio de trabajo, sin necesidad de cuenta:

**[Descargar GesTock 1.0.9 para Windows](https://github.com/Kreiros/GesTock/releases/latest)** · [descarga directa del instalador](https://github.com/Kreiros/GesTock/releases/download/v1.0.9/GesTock-1.0.9-instalador.exe) (132 MB)

1. Ejecute `GesTock-1.0.9-instalador.exe`. Windows muestra un aviso azul porque el instalador no está firmado: elija «Más información» y luego «Ejecutar de todas formas».
2. En el primer arranque, cree la cuenta de administrador y marque la casilla del catálogo de demostración (25 productos y 5 proveedores).

La aplicación funciona sin configuración adicional: vende, emite boletas con folios provisionales (sin validez ante el SII hasta cargar los folios que autoriza el SII) y cobra con tarjeta en modo simulado. El correo, la lectura de facturas con inteligencia artificial y el ambiente de prueba de las máquinas de pago necesitan los archivos de configuración del local, explicados más abajo.

### Configuración opcional: correo, facturas con IA y máquinas de pago

Tres funciones dependen de servicios externos con credenciales propias, que no viajan en el instalador ni en el repositorio. Se activan con dos archivos en la carpeta de datos de la aplicación:

| Archivo | Plantilla | Qué activa |
| :--- | :--- | :--- |
| `pagos.json` | [`pagos.ejemplo.json`](./pagos.ejemplo.json) | El cobro en el ambiente de prueba (*sandbox*) o en las máquinas reales de Transbank, Mercado Pago y SumUp |
| `configuracion.json` | [`configuracion.ejemplo.json`](./configuracion.ejemplo.json) | La lectura de facturas fotografiadas o escaneadas (Google Gemini), el envío de correos y la nube propia |

1. En GesTock, abra el menú **Archivo → Carpeta de datos** (es `%APPDATA%\GesTock\datos`).
2. Copie ahí la plantilla y quítele `.ejemplo` del nombre: `pagos.json` o `configuracion.json`.
3. Complete solo los campos que va a usar y guarde. Un campo vacío se ignora.
4. Cierre GesTock y vuelva a abrirlo: los archivos se leen al iniciar.

Para cobrar en el ambiente de prueba de Mercado Pago, sin dinero real, `pagos.json` lleva `PAGOS_MODO` en `sandbox`, el token de prueba en `MP_ACCESS_TOKEN` y `MP_SANDBOX_RESULTADO` en `processed`. Para el correo de Gmail se usa una contraseña de aplicación, no la de la cuenta. El paso a paso de cada máquina está en la [Guía de Máquinas de Pago](./docs/guia_maquinas_de_pago.docx).

Para usar una nube propia con la aplicación de escritorio, con Docker Desktop abierto y desde la carpeta del repositorio: copie `.env.example` como `.env` y defina en él `PGPASSWORD` (una clave cualquiera) y `JWT_SECRET` (32 caracteres o más), porque Docker Compose los exige aunque solo se levante la base; luego ejecute `docker compose up -d postgres` y ponga la misma `PGPASSWORD` en `configuracion.json`. La base queda disponible solo en el propio equipo.

Sin estos archivos la aplicación igual vende, cobra en modo simulado, lee las facturas en PDF digital con su lector local y avisa que el correo no se envió. Las credenciales nunca se suben al repositorio: quien evalúa el proyecto recibe las de prueba por un enlace privado.

---

## 1. Características Principales

* **Arquitectura dual nube y caja**: PostgreSQL 16 en la nube como base central multi-comercio y SQLite en cada caja. La venta se registra primero en el equipo, sin esperar a la nube.
* **Funcionamiento sin internet y sincronización**: las operaciones quedan marcadas con `is_dirty` y suben cuando el usuario sincroniza, con hasta 5 intentos por venta y un *Circuit Breaker* que evita esperar a una nube caída. Productos y proveedores se reconocen por su clave natural (SKU y RUT) entre la caja y la nube.
* **Aplicación de escritorio**: Electron con instalador NSIS. Los datos del local viven en una carpeta aparte, de modo que reinstalar o actualizar no los borra.
* **Interfaz React** en `front-end/` con **React 19 + TypeScript + Vite + Material UI**, en modo visual (tarjetas, para el mostrador) y modo técnico (tablas y atajos de teclado). `backend/public/` conserva un POS de respaldo que el servidor entrega solo si la interfaz React no está construida.
* **Facturación electrónica DTE (SII)**: emisión y timbrado (TED) con firma RSA-SHA1 de Boletas (39/41), Facturas (33/34), Guías de Despacho (52) y Notas de Crédito (61), con RCOF diario, pre-cálculo del F29 y armado del sobre de envío (ambiente de certificación).
* **Cumplimiento legal chileno**:
  * **Ley N° 20.956**: redondeo a la decena más próxima en pagos en efectivo; no aplica a pagos electrónicos.
  * **Ley N° 21.100**: venta de bolsas reutilizables estandarizadas a $1.000.
  * **Resolución Exenta N° 176**: por defecto se emite boleta también con tarjeta; un comercio con terminal de un operador autorizado puede elegir que el voucher la reemplace.
* **Cobro con tarjeta**: conexiones con Transbank POS Integrado (SDK oficial por USB o serie), Mercado Pago Point y SumUp, en tres modos: simulado (por defecto), sandbox del proveedor y producción. La venta se registra solo si la máquina aprueba. Ver [docs/guia_maquinas_de_pago.docx](./docs/guia_maquinas_de_pago.docx).
* **Control de caja y balance Z**: apertura con fondo inicial, egresos e ingresos de efectivo, arqueo ciego por denominación y reporte Z.
* **Vencimientos y mermas**: lotes con fecha de vencimiento, semáforo preventivo y consumo FEFO (*First-Expired, First-Out*, D.S. 977/96 MINSAL).
* **Reabastecimiento predictivo (ROP)**: velocidad diaria de venta, punto de reorden con stock de seguridad, órdenes de compra y envío por correo al proveedor.
* **Ingreso de facturas con IA**: lectura de facturas en PDF o imagen con **Google Gemini** (cadena de modelos con respaldo ante saturación) y un extractor local para PDF sin internet. Actualiza costos y propone precios con el margen configurado.
* **Alta de productos por código de barras**: consulta a **Open Food Facts** para completar nombre, marca, contenido y foto, y foto propia del producto tomada con la cámara.
* **Seguridad y roles**: sesiones JWT (`HS256`, 24 h) cuyo rol y estado se validan contra la base en cada petición, contraseñas con **Bcrypt** (costo 10), aislamiento por comercio en cada consulta, y vistas por rol: 6 para el cajero y 12 para el administrador.

---

## 2. Tecnologías Utilizadas

- **Lenguajes:** TypeScript (modo estricto), JavaScript (Node.js 22.13 o superior, 24 recomendado: el módulo `node:sqlite` funciona sin opciones desde esa versión), SQL.
- **Backend:** Express 4, con 83 endpoints REST.
- **Frontend:** React 19, TypeScript, Vite 8, Material UI 9, React Router 8, Zustand y TanStack Query.
- **Bases de datos:** PostgreSQL 16 (nube) y SQLite (caja local, mediante el módulo nativo `node:sqlite` de Node).
- **Escritorio:** Electron 44 y electron-builder con instalador NSIS.
- **Seguridad y red:** Helmet con CSP, CORS, límite de peticiones por dispositivo (`X-Device-ID`), JWT (`jsonwebtoken`) y Bcrypt (`bcryptjs`).
- **Servicios externos:** Google Gemini (lectura de facturas), Open Food Facts (fichas de productos) y un servidor SMTP para el correo.
- **Infraestructura:** Docker y Docker Compose.
- **Pruebas:** 403 pruebas unitarias en 33 suites (392 del servidor y 11 de contrato de la interfaz), 278 pruebas de integración en 26 suites (25 ejecutadas y 1 omitida, la de migraciones concurrentes, que necesita PostgreSQL real) medidas el 01-12-2026, y 421 pruebas de interfaz en 53 archivos, medidas el 12-12-2026, más 119 comprobaciones de extremo a extremo con 4 omitidas a propósito, medidas el 22-11-2026. Los 7 escenarios de rendimiento con percentiles se midieron el 16-11-2026.

---

## 3. Instrucciones de Despliegue y Ejecución Local

### Opción A: Docker Compose
```bash
# 1. Clonar el repositorio
git clone https://github.com/Kreiros/GesTock.git
cd GesTock

# 2. Variables de entorno: copiar la plantilla y completar en .env, antes de levantar,
#    las cuatro que el contenedor exige (corre en modo produccion):
#      PGPASSWORD=             una clave cualquiera para la base de la nube
#      JWT_SECRET=             32 caracteres o mas, distinta a la de ejemplo
#      INITIAL_ADMIN_EMAIL=    el correo de la primera cuenta de administrador
#      INITIAL_ADMIN_PASSWORD= su clave, de 8 caracteres o mas
cp .env.example .env

# 3. Levantar los contenedores
docker compose up --build
```
*Disponible en `http://localhost:3000/`, con la cuenta definida en `INITIAL_ADMIN_EMAIL`.* *Sin `PGPASSWORD` Docker Compose se detiene; con el `JWT_SECRET` de ejemplo el servidor no arranca; y sin la cuenta inicial no hay con qué entrar, porque en producción no se crean las cuentas de prueba.*

---

### Opción B: Ejecución directa con Node.js (desarrollo)

#### 1. Backend
En desarrollo el `.env` de ejemplo sirve tal cual: la caja trabaja con su base local aunque no haya nube, y se crean las cuentas de prueba `admin@gestock.cl` / `admin123` y `cajero@gestock.cl` / `cajero123`.
```bash
npm install
cp .env.example .env

# Migraciones secuenciales 001 a 024 (el servidor también las aplica al arrancar)
npm run migrate:sqlite   # caja local SQLite
npm run migrate:pg       # nube PostgreSQL, si está levantada

npm run dev
```

#### 2. Frontend React (Vite)
```bash
cd front-end
npm install
npm run dev
```
*Disponible en `http://localhost:5173/`.*

#### 3. Catálogo de demostración (opcional)
```bash
npm run datos:demo   # carga semillas/catalogo-demo.json; es aditivo y no pisa lo existente
```
Los perecibles del catálogo vencen a una cantidad de días contada desde la carga: dos lácteos quedan vencidos y tres vencen esta semana, para mostrar el aviso de la caja y el semáforo de Inventario. Como esos días avanzan desde la carga, para una demostración conviene cargarlo el mismo día. El catálogo se ofrece solo en el primer inicio: para verlo en un equipo donde GesTock ya se usó, cierre la aplicación, borre la carpeta de datos (menú Archivo → Carpeta de datos, en `%APPDATA%\GesTock\datos`) y ábrala de nuevo: pide la cuenta de administrador y ofrece el catálogo. Desinstalar no basta, porque la carpeta de datos se conserva. Borrarla elimina las ventas y las cuentas de esa base.

---

### Opción C: Aplicación de escritorio para Windows
```bash
npm run build:desktop    # compila el backend y la interfaz
npm run dist:win         # construye el instalador en release/
npm run app:actualizar   # construye el instalador y lo aplica sobre la instalación existente
npm run app:reparar      # solo aplica el último instalador construido
```
Reinstalar sobre la instalación existente conserva la carpeta de datos del usuario.

---

### Baterías de pruebas
```bash
npm run test:unit            # 403 pruebas unitarias del servidor y de contrato (33 suites)
npm test                     # 278 pruebas de integración (26 suites: 25 ejecutadas y 1 omitida sin PostgreSQL real)
npm --prefix front-end run test   # 421 pruebas de interfaz (Vitest, 53 archivos)
npm run test:e2e:frontend    # 119 comprobaciones de extremo a extremo y 4 omitidas, con el servidor levantado
npm run test:rendimiento     # 7 escenarios con percentiles, con el servidor levantado
npm run test:coverage:total  # cobertura del servidor
```

Para correr la integración contra el PostgreSQL real, con el contenedor levantado:
```bash
USE_REAL_PG=true npm test
```
Las pruebas usan una base propia, `gestock_test_db` (configurable con `PGDATABASE_TEST`), que se crea sola si no existe: nunca escriben en la base de la nube.

---

### Parámetros de acceso del entorno de desarrollo

| Parámetro | Valor | Detalle |
|---|---|---|
| **Servidor y POS** | `http://localhost:3000/` | Sirve la interfaz React construida |
| **Interfaz en desarrollo** | `http://localhost:5173/` | Servidor de Vite |
| **Sonda de salud** | `http://localhost:3000/health` | Estado de `cloud_postgres` y `local_sqlite` |
| **Catálogo de la API** | `http://localhost:3000/api` | Módulos y estado de la API |
| **Comercio de demostración** | `00000000-0000-0000-0000-000000000001` | Almacén Don Tito SpA |
| **Administrador de prueba** | `admin@gestock.cl` / `admin123` | Solo fuera de producción |
| **Cajero de prueba** | `cajero@gestock.cl` / `cajero123` | Solo fuera de producción |
| **Producción** | Sin cuentas de prueba | Definir `JWT_SECRET` (32 caracteres o más), `INITIAL_ADMIN_EMAIL` e `INITIAL_ADMIN_PASSWORD`; la aplicación de escritorio crea el administrador en el primer inicio |
| **Clave para integraciones** | Variable `API_KEY` (opcional) | Si se define, toda petición con cabecera `X-API-Key` debe traer ese valor |

---

## 4. Integrantes del Equipo y Roles

| Integrante | Rol en el Proyecto | Responsabilidades Principales |
|---|---|---|
| **Marcelo Alejandro Pino Valverde** | Líder de Proyecto / Arquitectura de Software & Backend Developer | Arquitectura 4+1, persistencia dual (PostgreSQL + SQLite) y sincronización, motor DTE/SII, Circuit Breaker, algoritmos ROP, ingreso de facturas con Gemini, seguridad JWT/Bcrypt, empaquetado de escritorio y pruebas del servidor. |
| **David Miranda Tobar** | Desarrollador Frontend / Diseñador UX-UI | Diseño de interfaces, SPA en React 19 / Vite / Material UI, dos modos de interfaz según la soltura del usuario (visual con tarjetas y fotos, técnico con tablas densas y atajos de teclado), caja y turnos, fotos y Open Food Facts en el alta, pruebas de interfaz y de extremo a extremo. |

---

## 5. Metodología de Trabajo
El proyecto se desarrolla bajo la metodología **RUP (Rational Unified Process)**, iterativa e incremental, organizada en tres fases académicas:
1. **Incepción y Elaboración (Fase 1 - 20%):** alcance, caso de negocio, análisis de los 62 RF y 31 RNF (ISO/IEC 25010), artefactos UML y modelo relacional inicial (15 tablas).
2. **Construcción (Fase 2 - 50%):** backend Node.js/TypeScript con persistencia dual, esquema de **31 tablas** (30 de las migraciones 001-024 más la tabla de control `_migrations`), frontend React 19 con roles, ingreso de facturas con IA, normativas chilenas (redondeo, DTE con timbre TED) y **670 pruebas automatizadas** del servidor (Jest) más 377 de interfaz (Vitest).
3. **Transición (Fase 3 - 30%):** ejecución del plan de pruebas, pruebas de rendimiento, operación sin conexión en terreno, auditoría de seguridad (PCI-DSS SAQ-A, Helmet CSP), empaquetado para producción y preparación de la defensa.

---

## 6. Documentación Oficial

Los documentos formales se publican en Word en la carpeta [`docs/`](./docs):
1. **[docs/arquitectura_sistema.docx](./docs/arquitectura_sistema.docx)**: arquitectura 4+1 de Kruchten, requisitos, resiliencia y catálogo de los 83 endpoints.
2. **[docs/base_de_datos.docx](./docs/base_de_datos.docx)**: modelo relacional dual (PostgreSQL + SQLite), las 31 tablas y las banderas de sincronización.
3. **[docs/guia_de_despliegue.docx](./docs/guia_de_despliegue.docx)**: instalación, variables de entorno, Docker Compose y aplicación de escritorio.
4. **[docs/manual_de_funcionalidades.docx](./docs/manual_de_funcionalidades.docx)**: manual de uso por pantalla y por rol, lo que el sistema hace solo y los límites declarados.
5. **[docs/estado_actual_proyecto.docx](./docs/estado_actual_proyecto.docx)**: informe de avance, carta Gantt y métricas.
6. **[docs/evidencia_pruebas_unitarias.docx](./docs/evidencia_pruebas_unitarias.docx)**: evidencia de las pruebas automatizadas del servidor.
7. **[docs/metodologia.docx](./docs/metodologia.docx)**: metodología RUP declarada y justificada, fases, iteraciones y correspondencia de artefactos.
8. **[docs/product_vision.docx](./docs/product_vision.docx)**: visión del producto: problema, usuarios, beneficio, diferenciación y alcance.
9. **[docs/requisitos_no_funcionales.docx](./docs/requisitos_no_funcionales.docx)**: los 31 requisitos no funcionales bajo ISO/IEC 25010, con método de verificación y estado medido.
10. **[docs/plan_de_pruebas.docx](./docs/plan_de_pruebas.docx)**: tipos de prueba, casos por épica, criterios, resultados de rendimiento y ensayo de aceptación con usuarios.
11. **[docs/definition_of_done.docx](./docs/definition_of_done.docx)**: criterios de aceptación del incremento.
12. **[docs/innovacion.docx](./docs/innovacion.docx)**: aportes de innovación implementados y verificados.

Los informes de trabajo entre los integrantes están en [`docs/informes/`](./docs/informes).

---

## Licencia
Propiedad de GesTock Team. Proyecto Aplicado de Título (APT — PTY4614), Duoc UC. Todos los derechos reservados.
