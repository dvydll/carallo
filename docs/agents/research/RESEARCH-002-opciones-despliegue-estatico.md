# RESEARCH-002 — Opciones de despliegue estático para la demo

## Información General

| Campo | Valor |
|-------|-------|
| **ID** | `RESEARCH-002` |
| **Fecha** | 2026-12-01 |
| **Issue** | `ISSUE-002` |
| **Estado** | GATE 1 aprobado |
| **Alcance** | Hosting gratuito de `mock/`, URL raíz y privacidad |
| **Fuentes** | Documentación oficial de Cloudflare Pages, Netlify y GitHub Pages |

## Propósito

Determinar la forma más sencilla y gratuita de publicar la demo para Adrián con una URL limpia, sin exponer el resto de la documentación del repositorio ni introducir build ni secretos.

Este documento es la entrada del **GATE 1** del `ISSUE-002`.

## Comandos y Evidencia

```bash
$ find . -maxdepth 2 -name 'index.html'
(sin resultados)

$ grep -nEi 'fonts\.googleapis|https?://|@import|url\(' mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html | head
11:  @import url('https://fonts.googleapis.com/css2?family=...');
62:  background-image:url("data:image/svg+xml,...");
993: function coverPhoto(input){...URL.createObjectURL(f)...}
994: function memoryPhoto(input){...URL.createObjectURL(f)...}
995: function addVideo(input){...URL.createObjectURL(f)...}

$ du -h mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html
1.4M    mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html

$ git status --short --branch
## develop...origin/develop
```

## Hallazgos

### 1. La demo es plenamente estática

- Un único fichero HTML de ~1,4 MB.
- No hay imágenes, CSS ni JS locales: solo Google Fonts y un SVG embebido en `data:`.
- Los controles de foto y vídeo usan `URL.createObjectURL` en el navegador: no necesitan backend ni almacenamiento.
- No hay variables de entorno ni secretos que configurar.

Conclusión: cualquier hosting estático sirve el fichero sin build.

### 2. Problema del entrypoint

No existe `index.html` en la raíz. Si el directorio de salida fuera la raíz del repo, además:

- se publicarían `AGENTS.md`, `docs/agents/**` y `CHANGELOG.md`;
- esos documentos contienen notas de proceso y referencias personales que no deben formar parte del sitio público.

Por eso conviene publicar **solo `mock/`** como directorio de salida.

### 3. Opciones de plataforma

| Opción | Límites gratuitos verificados (2026-12-01) | Ventaja | Inconveniente |
|--------|--------------------------------------------|---------|---------------|
| **Cloudflare Pages** | 500 builds/mes, 1 build concurrente, 20.000 ficheros, 25 MiB por fichero, 100 dominios propios | Mejor cuota; `_redirects` con proxy `200`; preview deploys | Requiere cuenta Cloudflare y conectar GitHub |
| **Netlify** | Free 300 créditos ≈ 20 deploys de producción/mes o ~15 GB de ancho de banda; privado hasta publicar | Muy fácil con GitHub; deploy previews ilimitados | Modelo de créditos menos predecible |
| **GitHub Pages** | 1 sitio por repo; publicar desde rama/carpeta; dominio propio | Cero terceros: ya está en GitHub | El sitio es **público aunque el repo sea privado**; URL con `/carallo/` |

Decisión del humano: **Cloudflare Pages**, pública con enlace, raíz limpia.

### 4. Cómo conseguir la raíz limpia en Cloudflare Pages

La documentación oficial indica que `_redirects` debe estar en el directorio de salida y admite **proxying con código `200`** mediante rutas relativas:

```txt
/   /sorpresa_seis_meses_adrian_rojo_azul_dorado.html   200
```

Esto sirve el contenido del HTML en `/` sin cambiar la URL visible. Es un rewrite/proxy, no un `302`, así que el enlace compartido queda limpio.

Matiz documentado: Cloudflare avisa de que serve contenido duplicado bajo dos rutas puede afectar al SEO. En una demo privada/regalo no es relevante; si se quisiera, se podría añadir un `_headers` con canonical.

### 5. Configuración de Pages recomendada

| Parámetro | Valor |
|-----------|-------|
| Repositorio | `dvydll/carallo` (conexión OAuth la hace el humano) |
| Producción | rama `develop` inicialmente; más adelante `main` tras merge |
| Framework preset | None |
| Build command | vacío |
| Build output directory | `mock` |
| Root directory | `/` |
| Dominio | `https://<proyecto>.pages.dev` |
| Dominio propio | no requerido |
| Secretos | ninguno |

Publicar `mock/` evita exponer la documentación interna del repo.

## Causa Raíz

La demo se añadió como artefacto versionado sin un entrypoint web ni configuración de hosting. No hay un problema de compatibilidad: solo falta una regla de raíz y la configuración del proveedor.

## Alternativas consideradas

**Plataforma**

- **A. Cloudflare Pages** — elegida.
- B. GitHub Pages — rechazada por el humano pese a ser la más rápida.
- C. Netlify — rechazada por el humano.

**URL**

- **A. Raíz limpia vía `_redirects` 200** — elegida.
- B. Ruta larga del fichero — rechazada por el humano.
- C. `index.html` con meta-refresh — alternativa universal, descartada porque cambia la URL final.
- D. Duplicar el HTML como `index.html` — descartada por duplicar 1,4 MB.

**Directorio de salida**

- **A. `mock/`** — elegida: no publica `docs/` ni `AGENTS.md`.
- B. Raíz del repo — rechazada por exposición documental innecesaria.

## Decisiones del GATE 0 (humanas)

| Decisión | Valor |
|----------|-------|
| Plataforma | Cloudflare Pages |
| Visibilidad | Pública con enlace |
| URL | Raíz limpia |

## Riesgos Abiertos

- El HTML contiene el nombre de Adrián y una marca temporal; ya fue aceptado en ADR-001 y ahora se hace público por decisión explícita.
- Google Fonts requiere red; sin conexión la tipografía cambia, pero la demo sigue funcionando.
- Cloudflare puede limitar la creación de nuevos proyectos durante las primeras 48 h de cuenta; documentado en sus límites.
- El humano debe conectar el repo y crear el proyecto: los agentes no tienen credenciales y no deben hacerlo.

## Conclusión y Siguiente Paso

La investigación confirma que el despliegue es trivial y gratuito. El siguiente paso, **tras aprobación en GATE 1**, es:

1. Crear `ADR-002` con la configuración concreta de Cloudflare Pages y el modelo de URL.
2. Pasar por **GATE 1b**.
3. Crear `PLAN-002` con la tarea mínima (`mock/_redirects`) y su verificación.
4. Pasar por **GATE 2** antes de crear la rama `feature/despliegue-estatico`.

No se ha modificado ningún fichero de despliegue ni se ha contactado con Cloudflare.
