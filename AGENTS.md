# AGENTS.md - Workspace CARSA

## Propósito y repositorios

Este workspace contiene tres repositorios Git independientes:

```text
Carsa/
├── carpark-app-2027/      # Cliente React Native + Expo
├── carpark-app-api-2027/  # API REST
└── carpark-db-2027/       # PostgreSQL local con Docker Compose
```

- La app consume la API para Android, iOS y Web.
- La API concentra validación, reglas de negocio, autenticación y persistencia.
- PostgreSQL local se levanta desde `carpark-db-2027/`; las migraciones viven y se ejecutan desde `carpark-app-api-2027/`.
- Remotos: `jcalvezar/carpark-app-2027`, `jcalvezar/carpark-app-api-2027` y `jcalvezar/carpark-db-2027` en GitHub.

## Aplicación cliente: `carpark-app-2027`

React Native, Expo y Expo Router con TypeScript. Las pantallas y layouts están en `src/app/`; componentes reutilizables en `src/components/`; autenticación global en `src/contexts/`; servicios HTTP en `src/services/`; almacenamiento de tokens en `src/storage/`.

La app cuenta con login, registro, recuperación de contraseña, rutas privadas, pestañas de inicio/peritajes/reservas, configuración y notificaciones. El registro permite crear una empresa como `owner` o unirse como `member` mediante una invitación ligada a un email. La invitación se solicita y comparte desde Configuración.

Autenticación del cliente:

- Mantener access token en memoria.
- En móvil, guardar refresh token mediante la interfaz de `src/storage/secure-storage.ts` (Expo SecureStore); no usar AsyncStorage.
- En Web, usar el mecanismo de cookie HTTP-only de la API.
- Las rutas protegidas mejoran la UX; la autorización real corresponde al backend.
- Usar `EXPO_PUBLIC_API_URL` para la URL base; nunca poner secretos bajo `EXPO_PUBLIC_` ni commitear `.env` real.

Convenciones: TypeScript estricto, evitar `any` nuevo, código en inglés y textos visibles en español. Las pantallas delegan llamadas y lógica de negocio en servicios. Ejecutar `npm run lint` tras cambios.

## API: `carpark-app-api-2027`

Stack: Node.js, Express 5, TypeScript, PostgreSQL, Zod, Argon2id y JWT. Organización: rutas HTTP en `modules/*/*.routes.ts`, controladores para request/response, servicios para reglas de negocio, repositorios para persistencia, esquemas Zod para validación. Migraciones SQL en `src/migrations/`.

La API implementa autenticación, sesiones con refresh tokens rotatorios, recuperación de contraseña, negocios y flujo de invitación por email. La invitación genera un código alfanumérico de 8 caracteres, almacena su hash, lo asocia al email y negocio, y lo consume al completar el registro con el email correspondiente. La resolución pública del código entrega el email y nombre de empresa; la creación requiere usuario autenticado.

Rutas de autenticación actuales:

```text
GET  /health
POST /api/auth/login
POST /api/auth/register
POST /api/auth/invitations
POST /api/auth/invitations/resolve
POST /api/auth/refresh
POST /api/auth/logout
GET  /api/auth/me
POST /api/auth/forgot-password
POST /api/auth/reset-password
```

Migraciones existentes: `001_init.sql`, `002_password_reset_tokens.sql`, `003_businesses.sql` y `004_email_invitations.sql`. Aplicar migraciones con `npm run migrate` desde el repositorio de API; no editar el esquema de la base compartida manualmente cuando corresponda una migración versionada.

Validación del API: ejecutar `npm run typecheck` y `npm run build` en la API. Para cambios de contrato integrado, revisar también el lint de la app. No afirmar que una función está probada de punta a punta si solo pasó compilación o validaciones estáticas.

Pendiente conocido: protección CSRF, rate limiting, integración con proveedor de correo real, autorización más granular, aislamiento por negocio en futuros módulos operativos y pruebas automatizadas. No describir estas funciones como implementadas.

## Base de datos local: `carpark-db-2027`

Contiene PostgreSQL para desarrollo mediante Docker Compose. Usa `README.md` para iniciar/detener el servicio y configurar la conexión. El puerto está enlazado a localhost; no exponerlo a interfaces de red sin un requerimiento explícito.

No commitear `.env`, credenciales ni secretos. La configuración local debe coincidir con `DATABASE_URL` de la API. Usar migraciones versionadas de la API para cambios de esquema.

## Contrato de registro e invitaciones

Hay exactamente dos caminos de alta:

1. **Con invitación:** un miembro autenticado invita a un email concreto. El código debe identificar ese email y negocio; al resolverlo, la app muestra esos datos, bloquea la edición del email y solicita contraseña. La API vuelve a comprobar la coincidencia y asocia a la persona como `member`; el código se consume una sola vez.
2. **Sin invitación:** la persona ingresa nombre de empresa, email y contraseña; la API crea empresa y usuario con rol `owner`. No genera un código genérico al crear la empresa.

La validación y autorización corresponden a la API; el cliente implementa la presentación del flujo. No permitir que un código dirigido a una dirección se use para registrar otra.

## Convenciones compartidas

- Validar entradas externas en backend con Zod y responder con códigos HTTP apropiados.
- Mantener SQL parametrizado, acceso a datos en repositorios y fechas en UTC.
- No exponer SQL, stack traces, secretos ni excepciones internas; no registrar contraseñas o tokens.
- No inventar roles, permisos ni reglas de negocio sin requerimiento explícito.
- No crear commits ni ejecutar `git push` por iniciativa propia; el usuario gestiona commits y pushes.
- Al finalizar, resumir archivos modificados y validaciones realizadas; no incluir archivos `.env` en cambios.
- Para cambios integrados, revisar contrato API primero, luego persistencia/servicios y cliente, y comprobar consistencia entre los tres repositorios.
