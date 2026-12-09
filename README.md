# dcid-m3-auth

Microservicio de autenticación basado en Node.js, Express y PostgreSQL.

## GitHub Actions: conceptos básicos

GitHub Actions ejecuta tareas automáticamente a partir de eventos en GitHub,
como un `push` o la apertura de un pull request (PR). También permite iniciar
algunos flujos manualmente. Un **workflow** es el archivo YAML que define esas
tareas; una ejecución concreta del workflow se llama **run**.

Un **pipeline** es una secuencia de tareas automatizadas. En GitHub Actions
se implementa mediante uno o más workflows. Cada workflow contiene **jobs**,
y cada job tiene **steps** (pasos). Un **runner** es la máquina que ejecuta
un job: aquí GitHub proporciona una VM Linux nueva para cada job y la descarta
al terminar. Una **action** es un componente reutilizable dentro de un paso.
Azure DevOps tiene conceptos parecidos, aunque usa otra plataforma y sintaxis.

Un **artefacto** es un archivo generado durante una ejecución y guardado en
GitHub para descargarlo o compartirlo entre jobs. Por ejemplo, puede ser un
reporte de pruebas o un paquete listo para desplegar. No es lo mismo que una
caché, que se usa para acelerar ejecuciones posteriores.

## Pipeline preparado

El workflow está en [`.github/workflows/ci.yml`](.github/workflows/ci.yml).
Se activa con cada `push`, los eventos habituales de pull request y
manualmente mediante `workflow_dispatch`. Ejecuta tres jobs independientes:

1. **Pruebas**: instala dependencias con `npm ci` y Node.js 22, verifica la
   sintaxis y ejecuta las pruebas. Guarda el reporte JUnit como artefacto
   `reporte-pruebas`, incluso cuando fallan las pruebas si se generó el archivo.
2. **Código**: ESLint con `eslint-plugin-security` analiza `src` y falla ante
   cualquier advertencia o error. Es un análisis de patrones, no una garantía
   de seguridad; las advertencias pueden requerir revisión por falsos positivos.
3. **Contenedor**: Hadolint analiza el Dockerfile y falla ante cualquier nivel
   de hallazgo; después se construye y arranca la imagen, y Grype busca
   vulnerabilidades en la imagen. Grype muestra los hallazgos en los logs,
   pero no falla por vulnerabilidades de ninguna severidad (`fail-build: false`).
   Esto no corrige ni elimina los riesgos; un error al ejecutar el escaneo
   todavía puede hacer fallar el job.

Un fallo detiene los pasos posteriores del mismo job y hace fallar el workflow,
pero los otros jobs independientes pueden continuar para dar sus resultados.
Los artefactos se conservan hasta 7 días, sujetos a las políticas del repositorio.
El escaneo de código no reemplaza un escáner de secretos ni de dependencias.

El proyecto no tiene una etapa de compilación de JavaScript. La prueba existente
solo verifica que el modelo exporta algo. El arranque del contenedor comprueba
`/health` sin base de datos, no la integración con PostgreSQL, otros servicios
ni el login. El workflow no publica la imagen ni despliega.

No se necesitan secrets ni un archivo `.env` para este pipeline: las pruebas
actuales no usan la base de datos. Para futuras etapas que sí necesiten
credenciales, usar GitHub Secrets y nunca subir credenciales reales al código,
los logs o los artefactos.

## Cómo ejecutarlo en GitHub

La carpeta `auth` es la raíz del repositorio Git. Los cambios locales no se
ejecutan en GitHub hasta que hagas commit y push. Por ejemplo, desde PowerShell,
ubicado en `auth`, podés crear una rama:

```powershell
git switch -c ci-github-actions
git add .github\workflows\ci.yml Dockerfile .dockerignore eslint.config.js package.json package-lock.json README.md
git commit -m "Configurar integración continua"
git push -u origin ci-github-actions
```
(Texto de prueba)
El `push` inicia una ejecución. En GitHub, abrí el repositorio y entrá a la
pestaña **Actions**; seleccioná **CI**, la ejecución y un job para ver los
pasos y sus logs. Al final de la página de la ejecución
aparece **Artifacts**, donde podés descargar `reporte-pruebas` si se generó.
También podés abrir un PR hacia la rama principal: GitHub ejecutará el workflow
para el PR y mostrará el resultado en sus checks.

Para ejecutarlo manualmente, primero incorporá el workflow a la rama
predeterminada del repositorio. Después entrá en **Actions > CI > Run workflow**,
elegí la rama y confirmá. GitHub Actions debe estar habilitado en el repositorio;
la disponibilidad y los límites de uso dependen de la cuenta y sus políticas.

## Probar localmente

Con Node.js 22 instalado, desde `auth`:

```powershell
npm ci
npm test
```

`npm ci` reemplaza la carpeta `node_modules` local. Para iniciar el servicio
aparte se requiere configurar el entorno y, para las operaciones que la usan,
PostgreSQL. Consultá las variables esperadas en [`.env.example`](.env.example);
sus valores son ejemplos y deben reemplazarse en un entorno real.

## Docker

Desde esta carpeta, con Docker disponible:

```powershell
docker build -t entradasya-auth .
docker run --rm -p 3001:3001 --env-file .env entradasya-auth
```

Configurá `.env` con valores reales antes de iniciar. `PORT` debe coincidir con
el puerto interno publicado; el contenedor necesita una red y direcciones
accesibles para PostgreSQL y los otros servicios. `localhost` dentro del
contenedor se refiere al propio contenedor, no a la computadora anfitriona.
La imagen contiene `schema.sql`; la inicialización de la base de datos sigue
siendo un paso separado, por ejemplo `docker run --rm --env-file .env
entradasya-auth npm run db:init`, con la red adecuada.

## Más información

- [Introducción a GitHub Actions](https://docs.github.com/es/actions/about-github-actions/understanding-github-actions)
- [Almacenar y compartir artefactos](https://docs.github.com/es/actions/tutorials/store-and-share-data)
