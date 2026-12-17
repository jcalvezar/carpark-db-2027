# AGENTS.md - Workspace CARSA

## Propósito del workspace

Este workspace contiene los dos componentes principales del proyecto CARSA:

```text
prueba-rn/
├── carsa/      # Aplicación cliente React Native + Expo
├── carsa-api/  # API REST backend
└── carsa-db/   # PostgreSQL local con Docker Compose
```

El sistema completo está compuesto por una aplicación multiplataforma y una API centralizada:

- `carsa` consume la API y ofrece la interfaz para Android, iOS y Web.
- `carsa-api` concentra la lógica de negocio, autenticación, autorización y persistencia.
- La aplicación no debe implementar como sustituto validaciones o reglas que correspondan al backend.
- Android, iOS y Web deben consumir contratos HTTP compatibles y consistentes.

## Repositorios remotos

- Aplicación: `https://github.com/jcalvezar/carpark-app-2027.git`
- API: `https://github.com/jcalvezar/carpark-app-api-2027.git`

Ambos proyectos son repositorios Git independientes.

---

# 1. Aplicación cliente: `carsa`

## Descripción

CARSA es una aplicación móvil multiplataforma construida con React Native y Expo. Utiliza Expo Router para navegación basada en archivos y está diseñada para ejecutarse en Android, iOS y Web.

## Stack tecnológico

- React Native `0.88.2`
- React `19.3.0`
- Expo SDK `58`
- Expo Router `58`
- TypeScript `6.0.3`
- Expo SecureStore `58`
- React Native Reanimated `4.7.1`
- React Native Gesture Handler `3.3.0`
- React Native Screens `4.31.0`
- React Native Safe Area Context `5.11.1`
- React Native Web `0.21.4`
- Expo Image `58`
- Expo Font `58`

## Ejecutar la aplicación

Desde `carsa/`:

```bash
npm install
npm start
npm run android
npm run ios
npm run web
npm run lint
```

## Estado actual de la aplicación

La estructura principal, navegación, tema, componentes reutilizables y almacenamiento seguro están creados. También existen una base de `AuthContext` y una abstracción sobre Expo SecureStore.

Estado por área:

- Área pública de autenticación: layout creado, pero las pantallas `login`, `register` y `forgot-password` todavía no existen.
- Área privada: layouts creados.
- Bottom Tabs: home, activity, peritajes y reservas están presentes o previstos en la estructura.
- Drawer o navegación secundaria: settings y notifications están creados.
- `AuthContext`: mantiene usuario y access token en memoria, y permite guardar/eliminar refresh token.
- Servicios HTTP: todavía no existe `src/services/` con una implementación consolidada.
- Renovación automática de tokens: pendiente.
- Restauración completa de sesión al iniciar: pendiente.
- Protección completa de rutas: pendiente de implementación funcional.

## Estructura real de `carsa`

```text
carsa/
├── assets/
├── scripts/
├── src/
│   ├── app/
│   │   ├── _layout.tsx
│   │   ├── (auth)/
│   │   │   └── _layout.tsx
│   │   └── (private)/
│   │       ├── _layout.tsx
│   │       ├── settings.tsx
│   │       ├── notifications.tsx
│   │       └── (tabs)/
│   │           ├── _layout.tsx
│   │           ├── index.tsx
│   │           ├── activity.tsx
│   │           ├── reservas.tsx
│   │           └── peritajes.tsx
│   ├── components/
│   ├── constants/
│   │   └── theme.ts
│   ├── contexts/
│   │   └── AuthContext.tsx
│   ├── hooks/
│   ├── storage/
│   │   ├── secure-storage.ts
│   │   └── secure-storage.web.ts
│   ├── types/
│   │   └── auth.types.ts
│   └── global.css
├── app.json
├── package.json
├── tsconfig.json
├── AGENTS.md
└── README.md
```

## Responsabilidades de directorios

- `src/app/`: rutas y layouts de Expo Router.
- `src/components/`: componentes visuales reutilizables.
- `src/components/ui/`: componentes genéricos sin lógica de negocio.
- `src/constants/`: colores, temas y constantes compartidas.
- `src/contexts/`: estado global de React.
- `src/hooks/`: hooks personalizados.
- `src/storage/`: persistencia de datos sensibles; usa SecureStore en móvil y tiene adaptación web.
- `src/types/`: contratos y tipos compartidos de TypeScript.
- `assets/`: imágenes, iconos y recursos estáticos.
- `scripts/`: scripts auxiliares del proyecto.

Los nombres de directorios entre paréntesis son grupos de rutas de Expo Router y no forman parte de las URLs.

## Navegación

- `(auth)`: rutas públicas sin sesión.
- `(private)`: rutas privadas que deberán requerir sesión válida.
- `(private)/(tabs)`: navegación principal:
  - `index`: Home.
  - `activity`: Activity.
  - `reservas`: reservas.
  - `peritajes`: peritajes.
- `(private)/settings.tsx`: configuración.
- `(private)/notifications.tsx`: notificaciones.

## Autenticación en el cliente

La estrategia de autenticación prevista es:

- Access token mantenido solamente en memoria.
- Refresh token almacenado mediante Expo SecureStore en plataformas móviles.
- Ningún token almacenado en `AsyncStorage`.
- `src/storage/secure-storage.ts` debe ser la única interfaz de acceso directo a Expo SecureStore.
- Logout debe eliminar el refresh token local y, cuando el backend esté implementado, revocar la sesión actual.
- Si falla la renovación del access token, la aplicación debe limpiar la sesión y redirigir al login.
- Las rutas protegidas mejoran la experiencia, pero la autorización real debe hacerse en el backend.

## Convenciones del cliente

- TypeScript estricto, sin `any` en código nuevo.
- Componentes funcionales y hooks.
- Las pantallas deben delegar llamadas HTTP y lógica compleja a servicios.
- Los componentes reutilizables deben mantenerse fuera de `src/app/`.
- Nombres de código en inglés.
- Textos visibles y comentarios de negocio pueden escribirse en español.
- Usar `@/` para imports absolutos configurados por alias.
- Ejecutar `npm run lint` antes de considerar finalizado un cambio.

## Variables de entorno del cliente

Cuando se configure la comunicación con la API:

- Usar `EXPO_PUBLIC_API_URL` para la URL base pública del backend.
- Nunca agregar secretos privados a variables con prefijo `EXPO_PUBLIC_`.
- No commitear archivos `.env` reales.

---

# 2. API REST: `carsa-api`

## Descripción

API REST central para CARSA. El backend concentra autenticación, autorización, lógica de negocio y persistencia para Android, iOS y Web.

## Stack tecnológico

- Node.js
- Express `5`
- TypeScript
- Zod
- jsonwebtoken
- cookie-parser
- CORS
- Helmet
- tsx

Dependencias todavía pendientes de arquitectura:

- Argon2id
- Motor de base de datos y migraciones
- Persistencia de refresh tokens
- Cookies HTTP-only
- Protección CSRF
- Rate limiting
- Framework de pruebas

## Ejecutar la API

Desde `carsa-api/`:

```bash
npm install
cp .env.example .env
npm run dev
npm run build
npm run start
npm run typecheck
```

## Estado actual de la API

Implementado actualmente:

- TypeScript en modo estricto.
- Aplicación Express y endpoint `/health`.
- PostgreSQL con migración inicial para usuarios y sesiones.
- Helmet, CORS, JSON parsing y cookie parsing.
- Validación centralizada de variables de entorno.
- Middleware centralizado de errores.
- Middleware de validación de cuerpo con Zod.
- Registro e inicio de sesión con Argon2id.
- Registro multi-tenant requerido: crear negocio como `owner` o unirse como `member` mediante invitación asociada a un email específico (ver contrato abajo). No marcar como implementado hasta completar app, API y migraciones.
- La API incluye `businessId` y rol en el usuario autenticado; todo futuro dato operativo debe consultarse dentro de ese negocio.
- Access tokens JWT con algoritmo explícito, issuer y audience.
- Refresh tokens opacos con persistencia de hashes, rotación y revocación.
- Cookies HTTP-only para Web.
- Recuperación de contraseña con tokens de un solo uso y correo simulado solo en desarrollo.
- Modularización inicial del dominio `auth`.

Pendiente:

- Protección CSRF.
- Integración con un proveedor real de correo.
- Rate limiting.
- Reglas de autorización más completas.
- Facturación y aislamiento por negocio en módulos operativos todavía no implementados.
- Pruebas automatizadas.

No se debe describir como implementada ninguna función pendiente.

## Contrato requerido: registro y códigos de invitación

El registro debe ofrecer exactamente estos dos flujos:

1. **Con código de invitación:** un usuario de la empresa genera una invitación para un email específico y comparte el código con esa persona. Al ingresar el código, la app debe obtener y mostrar el email invitado y, si está disponible, el nombre de la empresa. El email queda bloqueado para edición. La persona invitada solo ingresa la contraseña que elija; la API debe validar que el código corresponde a ese email antes de crear la cuenta y asociarla a la empresa como `member`.
2. **Sin código de invitación:** la persona ingresa nombre de empresa, email y contraseña. La API crea la empresa y la cuenta, y asigna el rol `owner`.

El código no es una invitación genérica a la empresa: queda ligado al email destinatario. No permitir completar el alta con otro email usando ese código. La validación y la asociación a la empresa son responsabilidad de la API; el cliente presenta el flujo y bloquea la edición del email tras resolver el código.

Este contrato describe el comportamiento requerido; no debe considerarse implementado hasta que API, esquema/migraciones y app lo soporten de punta a punta.

## Estructura real de `carsa-api`

```text
carsa-api/
├── src/
│   ├── app.ts
│   ├── server.ts
│   ├── config/
│   │   ├── env.ts
│   │   └── database.ts
│   ├── middlewares/
│   │   ├── error.middleware.ts
│   │   └── validation.middleware.ts
│   └── modules/
│       └── auth/
│           ├── auth.routes.ts
│           ├── auth.controller.ts
│           ├── auth.service.ts
│           ├── auth.repository.ts
│           ├── auth.middleware.ts
│           └── auth.types.ts
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
├── AGENTS.md
└── README.md
```

## Arquitectura de la API

- `routes`: define endpoints y middleware HTTP.
- `controller`: maneja request/response y llama a servicios.
- `service`: contiene reglas de negocio y coordinación.
- `repository`: aísla operaciones de persistencia.
- `schemas`: valida entradas con Zod.
- `types`: contratos específicos del módulo.

Las rutas no deben contener lógica de negocio y los controladores no deben acceder directamente a la base de datos.

## Endpoints existentes

```text
GET  /health
POST /api/auth/login
POST /api/auth/register
POST /api/auth/refresh
POST /api/auth/logout
GET  /api/auth/me
```

Formato esperado de éxito:

```json
{
  "data": {
    "id": "123"
  }
}
```

Formato esperado de error:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data"
  }
}
```

## Variables de entorno de la API

- `NODE_ENV`: `development`, `production` o `test`; por defecto `development`.
- `PORT`: puerto del servidor; por defecto `3000`.
- `DATABASE_URL`: URL obligatoria de PostgreSQL para persistencia y migraciones.
- `JWT_ACCESS_SECRET`: obligatorio y con al menos 32 caracteres.
- `JWT_ACCESS_EXPIRES_IN`: por defecto `15m`.
- `WEB_ORIGIN`: origen permitido para CORS; por defecto `http://localhost:8081`.
- `COOKIE_SECURE`: por defecto `false`.
- `COOKIE_SAME_SITE`: `strict`, `lax` o `none`; por defecto `lax`.

No commitear `.env`, credenciales ni secretos.

## Convenciones de la API

- Base REST: `/api`.
- Usar Zod para validar entradas externas.
- Usar errores JSON centralizados y códigos HTTP apropiados.
- Mantener la persistencia dentro de repositorios.
- Mantener el acceso a datos separado de lógica de negocio.
- Usar UTC e ISO 8601 para fechas y timestamps.
- No exponer excepciones internas, SQL, stack traces ni secretos.
- No registrar contraseñas, access tokens, refresh tokens o cookies de sesión.
- Usar parámetros para evitar SQL concatenado una vez seleccionada la base de datos.

## Seguridad requerida

- Hash Argon2id para contraseñas.
- Access tokens cortos, mantenidos en memoria por el cliente móvil.
- Refresh tokens opacos y aleatorios.
- Persistir únicamente hashes de refresh tokens en la base de datos.
- Rotación de refresh tokens y detección de reutilización.
- Logout que revoca la sesión actual.
- Validación de firma, expiración, issuer y audience cuando estén configurados.
- Restricción explícita del algoritmo JWT.
- CORS explícito sin wildcard con credenciales.
- Cookies HTTP-only, Secure en producción y SameSite apropiado para Web.
- Protección CSRF para autenticación por cookies.
- SecureStore para refresh tokens móviles.
- No usar `localStorage`, `sessionStorage` ni `AsyncStorage` para tokens.
- HTTPS obligatorio en producción.

---

# Convenciones globales del proyecto

## Estado de módulos

Dominios previstos:

- `auth`: autenticación, login, registro, sesiones y logout.
- `users`: perfiles y datos de usuario.
- `vehicles`: vehículos, identificación, propiedad y estado.
- `parking`: ubicaciones físicas y asignaciones de vehículos.
- `reservations`: solicitudes, requisitos y seguimiento de reservas.
- `inspections`: peritajes, observaciones, fotografías y resultados.

No crear roles, permisos ni reglas de negocio que no estén definidos por un requerimiento explícito.

## Flujo Git

- No crear commits ni ejecutar `git push` por iniciativa propia. El usuario gestiona commits y pushes.
- Después de completar cambios, dejarlos en el working tree y resumir los archivos modificados; publicar cambios solo si el usuario lo pide explícitamente.

## Desarrollo antes de finalizar tareas

1. Revisar la estructura y el alcance del cambio en ambos repositorios.
2. Ejecutar `npm run lint` o validaciones equivalentes en `carsa`.
3. Ejecutar `npm run typecheck` y `npm run build` en `carsa-api`.
4. Revisar impactos de seguridad y autenticación.
5. Verificar que no se hayan agregado secretos ni archivos `.env`.
6. No publicar como implementado un scaffolding o lógica incompleta.
7. Actualizar los README específicos y este documento cuando cambie la arquitectura.

## Flujo recomendado para cambios integrados

1. Definir primero el contrato HTTP en la API.
2. Validar request y response con Zod en el backend.
3. Implementar el servicio y repositorio correspondientes en la API.
4. Crear el consumidor HTTP en `carsa`.
5. Mantener access/refresh tokens fuera de estructuras inseguras.
6. Probar Android, iOS y Web cuando el cambio afecte autenticación o navegación.
