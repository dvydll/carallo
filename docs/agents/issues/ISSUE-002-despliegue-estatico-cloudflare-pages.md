# ISSUE-002 — Despliegue estático de la demo en Cloudflare Pages

## Información General

| Campo | Valor |
|-------|-------|
| **ID** | `ISSUE-002` |
| **Fecha** | 2026-12-01 |
| **Reportado por** | dvyd (humano) |
| **Prioridad** | Media |
| **Estado** | Resuelto en local; publicación pendiente |
| **Entorno** | Desarrollo / Despliegue |

## Descripción

Publicar gratuitamente la demo/regalo para Adrián alojada en `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` usando Cloudflare Pages.

El humano ha decidido en el GATE 0 de este issue:

- plataforma: **Cloudflare Pages**;
- visibilidad: **pública con enlace**;
- URL: **raíz limpia** (`https://<proyecto>.pages.dev/` abre la demo directamente).

Hoy el repositorio no tiene configuración de despliegue ni `index.html` en la raíz, por lo que la demo solo sería accesible por una ruta larga.

## Pasos para Reproducir

1. Ejecutar `find . -maxdepth 2 -name 'index.html'` → no hay resultado en la raíz.
2. Ejecutar `du -h mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` → ~1,4 MB.
3. Revisar las referencias del HTML → solo Google Fonts y un SVG embebido; no hay assets locales.
4. Comprobar que el repo remoto tiene `develop` publicada.
5. Observar que no existe ningún proyecto de Pages ni fichero `_redirects`.

## Comportamiento Esperado

- Un proyecto de Cloudflare Pages conectado a `dvydll/carallo`, rama `develop`.
- Sin comando de build; directorio de salida `mock/`.
- La URL `https://<proyecto>.pages.dev/` sirve la demo sin mostrar el nombre de fichero largo en la barra de direcciones.
- Acceso público mediante enlace, sin autenticación.
- Cero coste dentro de los límites gratuitos documentados.

## Comportamiento Actual

- No hay despliegue configurado.
- No hay `index.html` ni `_redirects`.
- La demo existe solo como fichero versionado en `mock/`.

## Evidencia

### Logs relevantes

```text
$ find . -maxdepth 2 -name 'index.html'
(sin resultados)

$ du -h mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html
1.4M    mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html

$ git status --short --branch
## develop...origin/develop
```

Límites gratuitos consultados en documentación oficial (2026-12-01):

- Cloudflare Pages Free: 500 builds/mes, 20.000 ficheros, 25 MiB por fichero, 100 dominios propios.
- `_redirects`: admite proxying relativo con código `200`.
- Netlify Free: 300 créditos, ~20 deploys de producción/mes o ~15 GB de ancho de banda.
- GitHub Pages: 1 sitio por repositorio; público aunque el repo sea privado.

### Capturas de pantalla

No aplica.

## Contexto Técnico

| Campo | Valor |
|-------|-------|
| **Componente** | `mock/` — demo estática para Adrián |
| **URL afectada** | `https://<proyecto>.pages.dev/` (por asignar) |
| **Navegador** | Cualquiera; dependencia externa de Google Fonts |
| **Versión** | Commit `8688b52`, repositorio SHA-256 |

## Análisis de Causa Raíz

La demo se versionó como un fichero HTML con nombre descriptivo, pero no se definió ningún entrypoint web ni configuración de hosting. Cloudflare Pages puede servirla tal cual; falta únicamente decidir el directorio de salida y añadir una regla de raíz. El detalle está en `RESEARCH-002-opciones-despliegue-estatico.md`.

## Solución Propuesta

1. Registrar el issue y la investigación → **GATE 1**.
2. Crear `ADR-002` con la configuración concreta de Pages → **GATE 1b**.
3. Crear `PLAN-002` → **GATE 2**.
4. Crear rama `feature/despliegue-estatico` desde `develop`.
5. Añadir `mock/_redirects` con el proxy de raíz y verificar → **GATE 3** → commit local.
6. El humano hace `push` y configura el proyecto en Cloudflare.

## Resolución

| Campo | Valor |
|-------|-------|
| **Resuelto por** | |
| **Fecha de resolución** | |
| **Commit** | Commit de cierre de ISSUE-002 tras el GATE 3 |
| **Notas** | |
