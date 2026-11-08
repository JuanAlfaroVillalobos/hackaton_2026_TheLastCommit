# API de Vecinos

API REST en Express. Es el **único intermediario con Firebase**: la app solo hace `fetch` (funciona en la compilación web y en Expo Go, sin Android Studio ni SDK de Firebase) y la API escribe en Firestore con `firebase-admin`.

Las colecciones se migran a Firestore una por una; las que aún no se implementan siguen **simuladas en memoria** con sus semillas.

| Colección | Dónde vive |
| --- | --- |
| `alertas`, `celdas` (botón SOS) | Firestore con `ALMACEN=firestore`; memoria si no |
| Todo lo demás (usuarios y sesión, favores, directorio, ayuda humanitaria) | Memoria (mock) |

## Levantar

```bash
cd api
npm install
cp .env.ejemplo .env   # opcional: sin .env todo queda en memoria, como antes
npm run dev            # http://localhost:3000/api/v1, se recarga al guardar
```

### Guardar en Firestore

En `.env` pon `ALMACEN=firestore` y elige **una** fuente de credenciales:

- **Proyecto real (`vecinos-thelastcommit`):** en la consola de Firebase → Configuración del proyecto → Cuentas de servicio → *Generar nueva clave privada*. Guarda el JSON en `api/credenciales/cuenta-servicio.json` (git lo ignora; **no lo compartas por chat**) y define `GOOGLE_APPLICATION_CREDENTIALS=./credenciales/cuenta-servicio.json`. Si tienes `gcloud`, también sirve `gcloud auth application-default login`.
- **Emulador local (no toca el proyecto real):** necesita Java 17+ y `npm i -g firebase-tools`, no Android Studio. Desde la raíz del repo, `firebase emulators:start --only firestore`, y en `.env` pon `FIRESTORE_EMULATOR_HOST=127.0.0.1:8080`. La UI del emulador (http://localhost:4000) muestra los documentos.

La consola indica al arrancar a dónde va cada colección. Las reglas de `firestore.rules` siguen cerrando todo a los clientes: `firebase-admin` las ignora y la API es la única que escribe.

La consola muestra la URL que usa el celular (`http://<ip-de-tu-compu>:3000/api/v1`) y la cuenta de prueba:

- **Correo:** `ana@vecinos.pe` · **Clave:** `vecinos123` (todas las cuentas sembradas usan esa clave)

Variables (ver `.env.ejemplo`): `ALMACEN`, `FIREBASE_PROJECT_ID`, `GOOGLE_APPLICATION_CREDENTIALS`, `FIRESTORE_EMULATOR_HOST`, `PORT` (por defecto 3000) y `RETRASO_MS` (latencia artificial para ver los estados de carga).

Lo que está en memoria se reinicia cada vez que se levanta el servidor.

## Conectar la app

La app arma la URL sola con la IP de la computadora que corre Metro (`movil/src/nucleo/api/cliente.ts`). Si no llega (otra red, emulador, túnel), fíjala al levantar Metro:

```bash
EXPO_PUBLIC_API_URL=http://192.168.1.20:3000/api/v1 npx expo start
```

El celular y la computadora deben estar en la misma red Wi-Fi.

## Endpoints

Todas las rutas van bajo `/api/v1` y, salvo `auth/registro` y `auth/ingresar`, piden `Authorization: Bearer <token>`. Los errores responden `{ "error": "CODIGO", "mensaje": "…" }`.

| Método | Ruta | Qué hace |
| --- | --- | --- |
| GET | `/salud` (fuera de `/api/v1`) | Verifica que la API está arriba |
| POST | `/auth/registro` | `{ correo, clave, nombre, barrio? }` → `{ token, usuario }` |
| POST | `/auth/ingresar` | `{ correo, clave }` → `{ token, usuario }` |
| GET | `/auth/yo` | Usuario de la sesión |
| POST | `/auth/salir` | Cierra la sesión |
| GET · PATCH | `/vecinos/yo` | Perfil; el PATCH acepta `nombre`, `barrio` y `oficios` |
| GET | `/favores/publicaciones?estado=` | Muro (P04); el filtro por distancia lo hace la app |
| GET | `/favores/publicaciones/:id` | Una publicación |
| POST | `/favores/publicaciones` | `{ tipo, categoria, descripcion, oficioId?, lat?, lng? }`; RN-04: una necesidad activa |
| POST | `/favores/publicaciones/:id/aceptar` | «Yo te ayudo» → ACEPTADA |
| POST | `/favores/publicaciones/:id/cancelar` | Cancela la propia y libera RN-04 |
| GET · POST | `/directorio` | Economía local (`?tipo=oficio\|servicio\|comercio`) |
| GET | `/directorio/:id` | Un servicio |
| POST | `/directorio/:id/visto-bueno` | Suma un visto bueno |
| GET | `/ayuda-humanitaria/zona` | Centro de la zona de la demo |
| GET | `/ayuda-humanitaria/vecinos?todos=` | Vecinos que necesitan atención |
| GET · POST | `/ayuda-humanitaria/reportes` | Reportes de vulnerabilidad |
| POST | `/ayuda-humanitaria/reportes/:id/atender` | ABIERTO → EN_ATENCION |
| POST | `/ayuda-humanitaria/reportes/:id/resolver` | EN_ATENCION → RESUELTO (solo quien atiende) |
| GET · POST | `/ayuda-humanitaria/recursos` | Recursos críticos (`?modo=OFREZCO\|NECESITO`) |
| POST | `/ayuda-humanitaria/recursos/:id/asignar` | ABIERTO → ASIGNADO |
| GET | `/ayuda-humanitaria/fichas?todas=` | Contactos de emergencia aprobados |
| GET | `/emergencia/alertas?estado=` | Alertas SOS, de la más reciente a la más antigua |
| POST | `/emergencia/alertas` | Botón SOS (RF20): `{ lat?, lng?, canal? }`; sin ubicación usa la del perfil. Calcula la celda H3 y recalcula su conteo. **201** si es nueva; **200** con la misma alerta si el vecino ya tenía una ACTIVA en esa celda en los últimos 10 min (RN-12) |
| POST | `/emergencia/alertas/:id/cancelar` | Cancela una alerta propia y deja de contarla |
| GET | `/emergencia/celda?lat=&lng=` | Conteo de la celda (`alertantes`, `alertas` en 10 min) |

### Botón SOS en Firestore

- `alertas/{id}`: `autorId`, `autorNombre`, `lat`, `lng`, `celdaH3` (resolución 8), `estado` (`ACTIVA` · `ATENDIDA` · `CANCELADA`), `canal` (`APP` · `SMS`), `creadoEn` (ms).
- `celdas/{celdaH3}`: `alertantes` (vecinos distintos), `alertas`, `ventanaDesde`, `ultimaAlertaEn`, `actualizadoEn`. Se **recalcula entera** en cada alerta o cancelación (`src/modulos/emergencia/conteo.ts`), así que repetir el cálculo nunca descuadra el conteo.
- Pendiente (D2): comparar `alertantes` con los vecinos activos de la celda (RN-11), crear `emergencias/{id}` y notificar. Cuando haya otro escritor en `alertas` (p. ej. `procesarSms`), `recalcularCelda` se mueve a un trigger `onDocumentWritten('alertas/{id}')` en `functions/`.

Prueba rápida:

```bash
TOKEN=$(curl -s localhost:3000/api/v1/auth/ingresar -H 'Content-Type: application/json' \
  -d '{"correo":"ana@vecinos.pe","clave":"vecinos123"}' | node -pe 'JSON.parse(require("fs").readFileSync(0)).token')
curl -s localhost:3000/api/v1/favores/publicaciones -H "Authorization: Bearer $TOKEN"
```

## Estructura

```text
src/
  servidor.ts            arranque y puerto
  app.ts                 middlewares y montaje de /api/v1
  nucleo/
    repositorio.ts       interfaz Repositorio<T> + RepositorioMemoria
    repositorioFirestore.ts  Repositorio<T> sobre una colección de Firestore
    firebase.ts          firebase-admin (proyecto, emulador, credenciales)
    autenticacion.ts     tokens en memoria y middleware requiereSesion
    errores.ts           ErrorHttp y manejador
  datos/
    tipos.ts             formas de los documentos (copian movil/src/modulos/*/tipos.ts)
    semillas.ts          datos de arranque (copian movil/src/simulaciones/)
    almacen.ts           ← aquí se decide memoria o Firestore por colección
  modulos/<módulo>/rutas.ts
```

## Pasar otra colección a Firestore

1. En `src/datos/almacen.ts`, cambia `new RepositorioMemoria(semillas.x)` por `persistente('nombre', semillas.x)`.
2. Si la ruta necesita un campo calculado o una consulta nueva, se resuelve en la ruta; `Repositorio<T>` solo filtra por igualdad, para que Firestore no pida índices compuestos.
3. Las rutas y la app no cambian.

Para la sesión con Firebase Auth, `requiereSesion` (en `nucleo/autenticacion.ts`) pasa a verificar el ID token con `firebase-admin` y deja el `uid` en `res.locals.uid`, igual que ahora.
