# Semana 3 — Arquitectura Web, DOM, HTTP, APIs REST y Asincronía

## Objetivo
Comprender cómo se comunican Cliente y Servidor mediante HTTP (URLs, verbos, headers, status codes y CORS), visualizar cómo funciona el **DOM**, entender la **asincronía** (`Promise<T>`, `async / await`) y el manejo de errores con **`try / catch` + `throw`** (tema nuevo), probar endpoints en **Postman**, leer documentación interactiva **OpenAPI / Swagger**, consumir APIs REST reales con `fetch()` tipado en TypeScript, e inspeccionar peticiones en **DevTools (*Elements* + *Network*)**.

## Diccionario de la Industria
- **DOM (*Document Object Model*)**, árbol de nodos, eventos del navegador (`addEventListener`, `preventDefault`) y DevTools (*Elements* + *Network*)
- **Frontend (Cliente) vs. Backend (Servidor)**
- **Protocolo HTTP** (anatomía de una URL: path params vs. query params, *Request/Response*, verbos `GET`/`POST`/`PUT`/`PATCH`/`DELETE`, headers, status codes `200`, `201`, `400`, `401`, `403`, `404`, `500`)
- **API, API REST y CORS** (*Cross-Origin Resource Sharing*)
- **Cliente HTTP (Postman)** y lectura básica de documentación **OpenAPI / Swagger**
- **Single-thread y Event Loop** conceptual (por qué existe la asincronía para no congelar la pantalla)
- **Promesas (`Promise<T>`)**, `async / await`, **`try / catch` + `throw new Error()`** y **los 4 estados de toda UI** (*Loading, Empty, Error, Data*)

## Recursos Permitidos
- [es.javascript.info — Async/await](https://es.javascript.info/async-await)
- [es.javascript.info — Fetch](https://es.javascript.info/fetch)
- [es.javascript.info — Manejo de errores (`try..catch`)](https://es.javascript.info/try-catch)
- [MDN — Códigos de estado HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Status)
- [Postman Learning Center](https://learning.postman.com/)
- [Swagger / OpenAPI Docs](https://swagger.io/docs) · [Demo real: Spaceflight News Swagger UI](https://api.spaceflightnewsapi.net/v4/docs/)

---

## Elección de API Pública (¡Podés elegir la tuya!)
En clase usamos **PokéAPI** como guía paso a paso, pero para tu entregable **podés usar PokéAPI o elegir cualquier otra API pública que te motive**, siempre que cumpla estas 3 condiciones:
1. Sea **gratuita y sin API key obligatoria** (para no exponer claves en el repo ni trabarte con registros).
2. Devuelva **JSON** en el caso válido (`200 OK`) y un **código `404` real** al pedir un recurso inexistente.
3. Tenga **CORS habilitado** para poder consumirla desde el navegador en la Parte 2.

### APIs públicas 100 % verificadas en vivo (CORS abierto + `200` y `404` JSON reales)

| API | `GET` válido (`200 OK`) | `GET` inexistente (`404`) | Cómo buscar / filtrar | Notas útiles |
| :--- | :--- | :--- | :--- | :--- |
| **PokéAPI** *(ejemplo de clase)* | `https://pokeapi.co/api/v2/pokemon/pikachu` y `.../pokemon?limit=12` | `.../pokemon/noexiste999` | Por nombre `/pokemon/<nombre>` o listado `?limit=12` | En `/pokemon/pikachu` trae `sprites.front_default` y `types`. Para fotos en la lista `?limit=12`, podés usar la URL oficial por número (`.../official-artwork/${id}.png`) sin hacer 12 fetches extra. |
| **Rick & Morty** | `https://rickandmortyapi.com/api/character` | `.../character/999999` | `?name=rick` | Trae fotos (`image`). Si `?name=...` no existe devuelve `404`. |
| **DummyJSON Products** *(e-commerce)* | `https://dummyjson.com/products?limit=20` | `.../products/999999` | `/products/search?q=phone` | Trae fotos (`thumbnail`), precio y categoría. Búsqueda vacía devuelve `200` con `products: []`. |
| **DummyJSON Recipes** *(recetas)* | `https://dummyjson.com/recipes?limit=20` | `.../recipes/999999` | `/recipes/search?q=pizza` | Trae fotos (`image`), dificultad y cocina. Búsqueda vacía devuelve `200` con `recipes: []`. |
| **Spaceflight News** *(noticias espaciales)* | `https://api.spaceflightnewsapi.net/v4/articles/?limit=12` | `.../v4/articles/999999999/` | `?search=mars` | Trae fotos (`image_url`) y tiene **Swagger UI real** en `/v4/docs/`. |
| **SWAPI** *(Star Wars)* | `https://swapi.py4e.com/api/people/` | `.../people/999999/` | `?search=luke` | Sin imágenes (`imagen` es opcional en `TarjetaItem`). |

> Si querés usar otra API pública que no está en esta tabla, probala primero en **Postman** (verificando que devuelva `404` real al pedir un ID inexistente) y en el navegador (verificando que no tenga bloqueo CORS).

---

## Reglas Técnicas de esta Semana
- **Tipado estricto:** definí `interface` solo con los campos que vas a usar, respetando los **nombres exactos** del JSON de Postman. **Cero `any` y cero `enum`.**
- **Tipos explícitos en funciones asíncronas:** toda función `async` devuelve una promesa tipada (ej. `Promise<Pokemon>` o `Promise<void>`).
- **Doble defensa en `fetch()`:** `fetch()` **no** lanza error cuando el servidor responde `404` o `500`. Siempre validá `if (!response.ok) throw new Error(...)` **antes** de hacer `await response.json()`, y envolvé la llamada en `try / catch` con `catch (error: unknown)`.
- **URLs seguras:** al concatenar texto del usuario en una URL, usá `encodeURIComponent(termino)`.
- **Usar `const` por defecto** (`let` solo si cambia, prohibido `var`) y siempre `===` / `!==`.
- **Cero `node_modules/` ni `dist/` en Git:** el `.gitignore` ya los ignora y `evaluar-pr` bloquea el PR si se suben.

---

## Consigna (Entregable 3)
Trabajá dentro de `entregas/<tu-usuario-github>/semana-03/`:

### Paso 1 — Exploración previa en Postman (obligatoria antes de programar)
Antes de escribir una sola línea de código, probá en **Postman** al menos **2 peticiones `GET`** contra tu API elegida:
1. Una consulta válida que devuelva **`200 OK`** (ej. `GET https://pokeapi.co/api/v2/pokemon/pikachu`).
2. Un recurso inexistente que devuelva **`404 Not Found`** (ej. `GET https://pokeapi.co/api/v2/pokemon/noexiste999`).

Inspeccioná el **Status Code**, los **Headers** (`Content-Type: application/json`, `Access-Control-Allow-Origin`) y el **Body JSON** real. Dejá un breve resumen (las 2 URLs probadas, qué status devolvió cada una y qué campos elegiste tipar) en un comentario al inicio de `api-consola.ts` o en un `README.md` corto dentro de tu carpeta `semana-03/`.

### Paso 2 — Parte 1: Consumo por Consola en Node.js (`api-consola.ts`)
Creá `entregas/<tu-usuario-github>/semana-03/api-consola.ts` siguiendo estos **4 pasos claros** y ejecutalo con `node api-consola.ts`:

```bash
cd entregas/<tu-usuario-github>/semana-03
node api-consola.ts
```

Qué tiene que tener tu `api-consola.ts`:
1. **Paso 1 (Tipos):** tus `interface` exactas solo con los campos que vas a usar del JSON de Postman (**sin `any`**).
2. **Paso 2 (Función `async` de consulta):** una función `async` tipada (ej. `buscarPokemon(nombre: string): Promise<Pokemon>`) que haga `await fetch(url)`, valide `if (!response.ok) throw new Error(...)` y devuelva `(await response.json()) as TuInterface`.
3. **Paso 3 (Función con `try / catch`):** una función `async` (ej. `mostrarPokemon(nombre: string): Promise<void>`) que llame a tu función de consulta adentro de **`try / catch`**, transforme/muestre los datos prolijos (usando `.map()` o `.filter()` si corresponde) y capture el error sin que el programa explote.
4. **Paso 4 (`main()` con 2 pruebas reales):** ejecutá **1 caso válido (`200 OK`)** y **1 caso inexistente (`404 Not Found`)** y confirmá en la terminal que el primero imprime los datos y el segundo imprime tu mensaje de error atrapado limpiamente.

### Paso 3 — Parte 2: Esqueleto Web con Vite (`vanilla-ts` + Tailwind)
1. Copiá la carpeta [`clases/semana-03/web-starter/`](./web-starter/) dentro de tu entrega como:
   `entregas/<tu-usuario-github>/semana-03/web/`
2. Instalá dependencias y levantá el servidor local de Vite:
   ```bash
   cd entregas/<tu-usuario-github>/semana-03/web
   npm install
   npm run dev
   ```
   Abrí en Chrome/Brave la dirección local que te muestra la terminal (`http://localhost:5173`).
3. Completá **`src/main.ts`** *(no hace falta tocar `index.html` ni `src/ui.ts`, aunque te recomendamos leer `src/ui.ts` para ver cómo manipula el DOM)*:
   - Personalizá el encabezado con el nombre de tu API (`configurarEncabezado`).
   - Definí tus `interface` reales (sin `any`).
   - Implementá `buscarEnApi(termino: string): Promise<TarjetaItem[]>` para consultar tu API al cargar la página y al buscar/filtrar, validando `response.ok` y devolviendo `TarjetaItem[]`.
   - Verificá los **4 estados de la UI**:
     - **Cargando:** aparece `"Cargando datos desde la API..."` mientras se resuelve la promesa.
     - **Datos:** se renderizan las tarjetas en pantalla.
     - **Vacío:** si la búsqueda/filtro no tiene coincidencias, se muestra el estado vacío.
     - **Error:** si buscás algo que devuelve `404` o simulás corte de red en **DevTools → Network → Throttling: Offline**, se muestra el mensaje claro en el recuadro rojo.
4. Abrí **DevTools (`F12`)**:
   - En **Elements**, inspeccioná las tarjetas `<article>` generadas dentro de `#grilla-resultados`.
   - En **Network** (filtrando por `Fetch/XHR`), comprobá tus peticiones `GET`, el status code (`200` / `404`), el header CORS y el JSON en **Preview**.
5. Corré `npm run build` dentro de `web/` para verificar **cero errores de TypeScript** (`tsc --noEmit`) antes de hacer commit.

> **Nota sobre Git:** Subí tus avances en **al menos 2 o 3 commits separados** con mensajes descriptivos. Sugerencia:
> - Commit 1: `feat(semana-03): consumo de API por consola con fetch y try/catch`
> - Commit 2: `feat(semana-03): conectar API tipada en esqueleto web con estados de UI`

---

## Cómo entregarla
1. Actualizá tu fork (`Sync fork` en GitHub + `git checkout main` + `git pull origin main`).
2. Creá la rama `entrega/semana-03` (`git checkout -b entrega/semana-03`).
3. Trabajá solo dentro de `entregas/<tu-usuario-github>/semana-03/`.
4. Abrí el Pull Request con título claro (ej. `Entrega Semana 3 — PokéAPI` o el nombre de tu API) antes del **jueves a las 23:59** siguiendo [`docs/flujo-entregas.md`](../../docs/flujo-entregas.md), completando la declaración honesta de uso de IA y verificando que **`evaluar-pr` quede en verde**.
