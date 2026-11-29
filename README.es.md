<!-- hide -->
<div align="center">

# Obteniendo datos de APIs para Principiantes

![Tutorial certificado de 4Geeks Academy](https://img.shields.io/badge/4Geeks%20Academy-Tutorial%20certificado-2563eb)
![Autocorregido con LearnPack](https://img.shields.io/badge/LearnPack-Autocorregido-2563eb)
[![Abrir en GitHub Codespaces](https://img.shields.io/badge/Abrir%20en-Codespaces-fb5a1f?logo=github&logoColor=white)](https://codespaces.new/?repo=4GeeksAcademy/getting-data-from-apis-for-beginners)

</div>

![Imagen de portada del tutorial Getting Data from APIs for Beginners de 4Geeks Academy, con un robot morado sonriente y un bocadillo de diálogo verde junto al título del tutorial sobre un fondo gris claro](https://raw.githubusercontent.com/4GeeksAcademy/getting-data-from-apis-for-beginners/main/.learn/preview.png)

_Estas instrucciones también están [disponibles en inglés](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/README.md)._

<!-- endhide -->

Obteniendo datos de APIs para Principiantes es un tutorial de LearnPack con 11 pasos: una guía de bienvenida y 10 ejercicios de JavaScript autocorregidos. En cada uno completas una función `async solve(baseUrl)` que lanza una petición `GET` real contra una API de práctica local y devuelve un valor extraído de la respuesta JSON. La API expone tres endpoints de ejercicio — `/overview`, `/items` y `/items/:id` — y no pide clave, cuenta ni conexión a internet.

<!-- hide -->

## 📋 Sobre este tutorial

- **Dificultad:** fácil (`"difficulty": "easy"` en `learn.json`)
- **Duración estimada:** 8 horas
- **Lenguaje:** JavaScript (CommonJS, Node.js)
- **Temas:** JSON, API REST, `fetch`, HTTP, peticiones `GET`
- **Pasos:** 11 carpetas en `exercises/` — 1 de bienvenida + 10 ejercicios con nota
- **Corrección:** automática y aislada (`"graded": true`, `"grading": "isolated"`), un `test.js` por ejercicio, ejecutado con Jest 29.7.0
- **Idiomas:** español e inglés (cada ejercicio trae `README.md` y `README.es.md`)
- **Necesitas:** nada externo — la API de práctica es un único fichero de Node.js dentro del repositorio

<!-- endhide -->

## 🎯 ¿Qué vas a aprender?

Todo el tutorial gira en torno a una pregunta que nunca deja de aparecer en el trabajo real: *la API ya respondió, ¿cómo saco de ese JSON el dato que necesito?*

- Lanzar una petición `GET` con `fetch()` y leer el cuerpo con `await response.json()`.
- Sacar un valor del primer nivel de la respuesta.
- Recorrer objetos anidados con **notación de punto**, propiedad a propiedad.
- Llegar a claves que la notación de punto no puede tocar usando **notación de corchetes**: la API de práctica incluye a propósito claves con guion (`"api-version"`) y claves con espacio (`"full name"`).
- Indexar arrays y elegir el objeto correcto dentro de un array de objetos.
- Combinar propiedades de objeto, índices de array y corchetes en una misma ruta.
- Distinguir un endpoint de **colección** (`/items`, devuelve la lista y un contador) de uno de **detalle** (`/items/2`, devuelve un solo recurso) y decidir cuál pide el enunciado.
- Devolver el **tipo** correcto: los tests comparan con igualdad estricta, así que la cadena `"30"` no es el número `30`, ni `"true"` es el booleano `true`.
- Construir la URL a partir del argumento `baseUrl` que recibe tu función, en lugar de escribir a mano un host y un puerto.

## 👀 ¿Qué vas a construir?

Aquí no montas interfaz: rellenas una función pequeña por ejercicio, y el corrector revisa dos cosas, la petición que enviaste y el valor que devolviste. Estos son los 11 pasos, en orden:

- **`00-welcome`** — cómo funciona el tutorial, el flujo de trabajo recomendado y por qué escribir `http://localhost:3001` a mano rompe tu solución. Solo lectura, sin test.
- **`01-first-get`** — tu primer `GET /overview` y una cadena plana del primer nivel.
- **`02-basic-dot-notation`** — un valor escondido varios objetos más abajo en esa misma respuesta.
- **`03-basic-bracket-notation`** — una clave que la notación de punto directamente no puede expresar.
- **`04-arrays`** — llegar a un número concreto dentro de un array anidado en el JSON.
- **`05-array-of-objects`** — elegir el elemento correcto de un array y luego leer un campo suyo.
- **`06-mixed-json-paths`** — arrays, objetos y corchetes combinados en una sola ruta.
- **`07-get-by-id`** — el endpoint de detalle `GET /items/2` y un nombre anidado dentro de él.
- **`08-list-count`** — el endpoint de colección `GET /items` y el campo que dice cuántos recursos hay.
- **`09-first-item-title`** — `GET /items/1` y el título de ese recurso.
- **`10-item-status`** — un campo booleano, devuelto como booleano de verdad.

Cada carpeta con nota trae el enunciado en los dos idiomas, un `app.js` con el esqueleto de la función, el `test.js` que te corrige y una solución de referencia oculta.

## 🎓 ¿Qué necesitas antes de empezar?

- JavaScript básico: variables, funciones, objetos y arrays. No hacen falta bucles.
- Una idea funcional de `async` / `await`. No tienes que escribir tú la palabra `async`: el esqueleto de `app.js` ya es una función asíncrona.
- Node.js. El contenedor de desarrollo incluido usa Node 20 y reenvía los puertos 3000 y 3001.
- La CLI de LearnPack y su plugin de Node, que se instalan solos en Codespaces o en el contenedor.
- Y nada más. Sin clave de API, sin registro, sin base de datos y sin instalar paquetes de terceros: la API de práctica está escrita con el módulo `http` de la librería estándar y el `package.json` no declara dependencias.

## ✅ ¿Cómo funciona la corrección automática?

En `learn.json` la corrección está declarada como `isolated`, es decir, cada ejercicio se evalúa por su cuenta con su propio `test.js`. Diez de las once carpetas tienen uno; `00-welcome` es un paso de lectura y no tiene. Todos pasan por los helpers compartidos de `tests/shared/api-test-utils.js`, y conviene entender el mecanismo porque explica casi todos los intentos fallidos:

1. El test levanta **su propia instancia** de la API de práctica en un puerto libre al azar y te pasa esa dirección como `baseUrl`. Por eso escribir el host y el puerto a mano falla: el puerto cambia en cada ejecución.

2. Sustituye `global.fetch` por una envoltura que registra el método y la ruta de cada petición que haces. Si tu entorno no trae `fetch` nativo, instala un polyfill sobre el módulo `http` de Node, así que tu código puede llamar a `fetch` en cualquier caso.

3. Comprueba que la petición concreta que pide el ejercicio ocurrió de verdad, y lo dice sin rodeos en el mensaje de error: *"This exercise requires a real GET request to /items/2."* Devolver la respuesta correcta sin llamar a la API no aprueba.

4. Compara lo que devolviste con igualdad estricta (`!==`). El tipo y las mayúsculas cuentan: `"api is ready"` no es `"API is ready"`, ni el número `2` es la cadena `"2"`.

5. Cuando el valor no coincide, el mensaje imprime el valor esperado y el que devolviste, así que compáralos carácter a carácter antes de reescribir tu ruta del JSON. Las *comprobaciones negativas* que declara cada test se ejecutan después de esa comparación, así que este es el mensaje que verás normalmente.

El helper compartido también comprueba que `app.js` siga exportando una función, así que la línea `module.exports = solve;` del final del fichero debe quedarse tal cual.

## 💡 ¿Qué errores conviene evitar?

- **Imprimir en lugar de devolver.** `console.log()` no da puntos. El test lee el valor que `solve(baseUrl)` *retorna*.
- **Escribir el host a mano.** `http://localhost:3001` o `127.0.0.1:3001` no coinciden con el puerto aleatorio del corrector. Construye siempre la URL con `baseUrl`.
- **Devolver el resultado sin llamar a la API.** Retornar `"API is ready"` como literal falla, porque el registro de peticiones demuestra que nunca llamaste al endpoint.
- **Equivocarte de tipo.** El ejercicio `04` espera el número `30`, el `08` el número `2` y el `10` el booleano `true`. Si los pones entre comillas, dejan de ser el mismo valor.
- **Olvidar `await response.json()`.** Devolver el objeto `Response`, o una promesa, no es lo mismo que devolver el valor que hay dentro.
- **Usar notación de punto con una clave con guion.** `meta.api-version` se interpreta como una resta, no como una propiedad. Las claves con guiones o espacios necesitan corchetes.
- **Pedir el recurso equivocado.** `/items`, `/items/1` y `/items/2` devuelven formas y datos distintos. Lee el enunciado antes de elegir.
- **Tocar por debajo de la línea.** El comentario de `app.js` marca dónde termina tu código; si borras el export, el test ni siquiera llega a ejecutarse.

## ❓ Preguntas frecuentes

### ¿Necesito una clave de API o conexión a internet para hacer los ejercicios?

No. La API vive dentro del propio repositorio, en `api/server.js`. No pide autenticación, ni token, ni ningún servicio externo. Además es determinista: reconstruye los mismos dos elementos cada vez que arranca el proceso, así que los resultados esperados nunca cambian.

### ¿Tengo que ejecutar `npm run api` para que pasen los tests?

No. Cada test arranca su propia copia de la API en un puerto libre y te entrega esa dirección. `npm run api` levanta un servidor aparte en `http://127.0.0.1:3001` para que puedas *explorar* los endpoints desde el navegador, Postman o Thunder Client mientras averiguas la ruta del JSON. En VS Code y en Codespaces hay una tarea llamada "Start local API" que lo lanza al abrir la carpeta.

### ¿Cuál es la diferencia entre la notación de punto y la de corchetes?

La notación de punto (`response.user.profile`) solo funciona cuando la clave es un identificador válido: letras, dígitos, `_` y `$`, y sin empezar por número. La de corchetes (`response.meta["api-version"]`) acepta cualquier cadena, por eso es la única opción con claves que llevan guiones, espacios u otros símbolos. También es la que usas cuando la clave está guardada en una variable.

### Mi valor parece correcto pero el test sigue fallando, ¿por qué?

Suelen ser tres cosas. La primera, el tipo: `!==` considera distintos `"2"` y `2`. La segunda, las mayúsculas: `"api is ready"` no es `"API is ready"`. Y la tercera, la petición: si no enviaste exactamente el método y la ruta que pide el ejercicio, la comprobación falla antes de mirar tu valor, y el mensaje te dice qué método y qué ruta estaba esperando.

### ¿Qué datos devuelve la API de práctica?

`GET /overview` devuelve un mensaje, un perfil de usuario anidado, un bloque `meta` con las claves de guion y espacio, y un objeto `data` con una lista de resultados y una lista de pedidos. `GET /items` devuelve la colección más su contador. `GET /items/:id` devuelve un elemento envuelto en `data`. También existe `GET /health`, que responde `{ "ok": true }`. Cualquier otro método sobre `/items` o `/items/:id` contesta `405`; un id inexistente contesta `404` con un mensaje explicativo, y cualquier ruta que el servidor no reconoce contesta `404` también.

### ¿Puedo usar axios u otro cliente HTTP en vez de `fetch`?

Quédate con `fetch`. El corrector registra las peticiones envolviendo la función global `fetch`, así que un cliente que hable directamente con el módulo `http` de Node le resulta invisible, y la comprobación que exige una petición `GET` real falla aunque tu valor sea el correcto.

<!-- hide -->

## 📝 Tutoriales relacionados

- [Tutorial para Principiantes de Javascript (Interactivo)](https://4geeks.com/es/interactive-exercise/ejercicios-javascript-para-principiantes) — la base de sintaxis que este tutorial da por sabida.
- [Tutorial para Practicar Funciones de Javascript](https://4geeks.com/es/interactive-exercise/javascript-functions-exercises-tutorial-es) — argumentos y valores de retorno, que es justo de lo que va `solve(baseUrl)`.
- [Ejercicios de arrays y loops de Javascript interactivos](https://4geeks.com/es/interactive-exercise/javascript-array-loops-exercises-es) — más práctica con el acceso a arrays que usas aquí.
- [Domina Javascript Practicando](https://4geeks.com/es/interactive-exercise/master-javascript-exercises-es) — el siguiente paso cuando navegar JSON ya te salga solo.

## 🚀 Cómo empezar

1. Abre el repositorio en [GitHub Codespaces](https://codespaces.new/?repo=4GeeksAcademy/getting-data-from-apis-for-beginners) o en [Gitpod](https://gitpod.io#https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners.git).

2. Espera a que el contenedor termine de prepararse. Instala Jest 29.7.0, LearnPack 5.0.13 y el plugin `@learnpack/node` 1.1.15.

3. LearnPack suele abrirse solo. Si no lo hace, ejecuta esto desde la carpeta que contiene `learn.json`:

    ```bash
    learnpack start
    ```

4. Si quieres inspeccionar las respuestas a mano, arranca la API en una segunda terminal:

    ```bash
    npm run api
    ```

5. Abre `exercises/01-first-get/app.js`, completa la función `solve` y lanza el test desde el panel de LearnPack.

> 💡 Si Codespaces responde `bash: learnpack: command not found`, reconstruye el contenedor para que `.devcontainer` ejecute su instalación, o instala las herramientas a mano con `npm run setup:learnpack`.

## 💻 Instalación local

1. Asegúrate de tener Node.js 18 o superior, porque los ejercicios llaman a la función global `fetch`. El contenedor de desarrollo usa Node 20, que es la referencia más segura.

2. Instala LearnPack y su plugin de Node de forma global:

    ```bash
    npm install -g @learnpack/learnpack@5.0.13 && learnpack plugins:install @learnpack/node@1.1.15
    ```

3. Clona el repositorio y arranca el tutorial desde la raíz:

    ```bash
    git clone https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners.git
    cd getting-data-from-apis-for-beginners
    learnpack start
    ```

4. En una segunda terminal, levanta la API de práctica en el puerto 3001:

    ```bash
    npm run api
    ```

5. Para lanzar un test suelto directamente con Jest (el paquete no declara dependencias locales, así que Jest tiene que estar instalado de forma global):

    ```bash
    npm run test:sample
    ```

> 💡 En un entorno en la nube no des por hecho que `localhost` apunta a la API desde tu propia máquina. Usa la URL reenviada que te dé el entorno.

## 📚 Cómo están organizados los ejercicios

- `exercises/` — 11 carpetas numeradas, de `00-welcome` a `10-item-status`.
- Cada carpeta con nota contiene `README.md` y `README.es.md` (el enunciado), `app.js` (donde escribes), `test.js` (el corrector) y `solution.hide.js` (la solución de referencia, que LearnPack oculta).
- `00-welcome/` solo tiene los dos READMEs, porque todavía no hay nada que corregir.
- [`api/server.js`](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/api/server.js) — la API de práctica, escrita con el módulo `http` de Node y sin dependencias.
- [`tests/shared/api-test-utils.js`](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/tests/shared/api-test-utils.js) — los helpers compartidos detrás de la corrección: `runExercise` y `assertRequestMade` (más `assertRequestSequence`, disponible para comprobaciones de varios pasos).
- [`learn.json`](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/blob/HEAD/learn.json) — la configuración de LearnPack: título, duración, dificultad, tecnologías y modo de corrección.
- `.github/workflows/learnpack-audit.yml` — una GitHub Action que ejecuta `learnpack audit` en cada push y cada pull request a `main`.

## 🤝 Colaboradores

Creado por [@ehiber](https://github.com/ehiber) y [otros colaboradores](https://github.com/4GeeksAcademy/getting-data-from-apis-for-beginners/graphs/contributors).

Este y muchos otros proyectos son construidos por estudiantes como parte de los [programas de carrera](https://4geeksacademy.com/compare-programs) de [4Geeks Academy](https://4geeksacademy.com/).

<!-- endhide -->
