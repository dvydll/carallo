# ADR-002: Despliegue estático de la demo en Cloudflare Pages

- **Estado**: Aceptado (GATE 1b aprobado)
- **Fecha**: 2026-12-01
- **Autor**: dvyd (humano) / software-architect (coordinador)

## Contexto

La demo/regalo para Adrián vive en `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` (~1,4 MB). Es un fichero HTML estático: no tiene assets locales, no necesita build ni backend y solo depende externamente de Google Fonts. El repositorio ya tiene la rama `develop` publicada en GitHub.

El humano decidió publicarla de forma gratuita con una URL compartible, sin exponer el resto de la documentación del repositorio y sin introducir secretos ni infraestructura. En el GATE 0 del `ISSUE-002` se eligió:

- plataforma: **Cloudflare Pages**;
- visibilidad: **pública con enlace**;
- URL: **raíz limpia**;
- rama de producción inicial: **`develop`**.

La elección de plataforma y de modelo de publicación es una decisión arquitectónica (integración externa, superficie pública y flujo de despliegue), por lo que se documenta aquí antes del plan. El análisis completo está en `RESEARCH-002-opciones-despliegue-estatico.md`.

## Decisiones Consideradas

### Opción A: Cloudflare Pages sirviendo `mock/` con proxy de raíz

Crear un proyecto de Cloudflare Pages conectado a `dvydll/carallo`, sin build, con directorio de salida `mock/` y rama de producción `develop`. Añadir `mock/_redirects` con:

```txt
/   /sorpresa_seis_meses_adrian_rojo_azul_dorado.html   200
```

Esto sirve la demo en `https://<proyecto>.pages.dev/` sin cambiar la URL visible y sin publicar `AGENTS.md`, `docs/` ni `CHANGELOG.md`.

#### Pros

- Límites gratuitos holgados: 500 builds/mes, 20.000 ficheros, 25 MiB por fichero, 100 dominios propios.
- No requiere comando de build ni variables de entorno.
- `_redirects` con proxy `200` permite la raíz limpia sin duplicar el HTML.
- Publicar solo `mock/` mantiene la documentación interna fuera del sitio público.
- La rama `develop` ya existe en remoto, así que el despliegue puede activarse de inmediato.

#### Contras

- Requiere que el humano cree cuenta/proyecto en Cloudflare y conecte GitHub mediante OAuth.
- La documentación de Cloudflare advierte que servir el mismo contenido en dos rutas puede afectar al SEO; irrelevante para una demo con enlace directo.
- Google Fonts sigue siendo una dependencia de red externa.

### Opción B: GitHub Pages desde la raíz del repositorio

Activar Pages en GitHub para publicar la rama `develop` desde `/` o `/docs`.

#### Pros

- Cero proveedores nuevos: el repo ya está en GitHub.
- Configuración muy rápida desde Settings → Pages.

#### Contras

- El sitio sería **público aunque el repositorio sea privado**.
- Publicar desde `/` expondría `AGENTS.md`, `docs/` y `CHANGELOG.md`.
- La URL sería `https://dvydll.github.io/carallo/` y necesitaría igualmente un entrypoint raíz.
- El humano la rechazó explícitamente en el GATE 0.

## Decisión

**Opción elegida: Opción A — Cloudflare Pages sirviendo `mock/` con proxy de raíz desde `develop`.**

### Justificación

Es la opción que cumple las tres decisiones humanas (gratis, pública con enlace y raíz limpia) con el mínimo cambio en el repositorio: un único fichero `_redirects`. El directorio de salida `mock/` evita filtrar documentación interna. Cloudflare Pages tiene cuota gratuita suficiente y no exige build ni secretos.

## Consecuencias

### Positivas

- La demo queda accesible en una URL corta y compartible.
- No se duplica el HTML de 1,4 MB.
- La documentación de agentes no se publica.
- Cualquier push a `develop` actualiza automáticamente la demo.

### Negativas

- Hay que configurar el proyecto en Cloudflare fuera del repositorio.
- El enlace es público por decisión humana; quien lo tenga puede ver el contenido nominativo.
- Cloudflare puede limitar la creación de proyectos nuevos durante las primeras 48 h de una cuenta nueva.

### Riesgos Mitigados

- **Exposición documental**: mitigado publicando solo `mock/`.
- **URL larga**: mitigado con `_redirects` y proxy `200`.
- **Coste**: mitigado por los límites gratuitos verificados.
- **Secretos**: no se introducen; la conexión GitHub se hace con OAuth del humano.
- **Duplicidad de contenido**: aceptada como irrelevante para una demo; se podría añadir canonical si algún día importara.

## Implementación

1. Crear la rama `feature/despliegue-estatico` desde `develop` (tras GATE 2).
2. Añadir `mock/_redirects` con la regla de proxy de raíz.
3. Verificar que el fichero existe y que `mock/` sigue sin ignorarse.
4. Pasar GATE 3 y crear un commit local: `feat(deploy): publicar demo en cloudflare pages`.
5. El humano ejecuta `push` y en Cloudflare Pages configura:
   - repositorio `dvydll/carallo`;
   - rama de producción `develop`;
   - framework preset `None`;
   - build command vacío;
   - build output directory `mock`.
6. El humano comparte la URL `https://<proyecto>.pages.dev/`.

## Referencias

- `docs/agents/issues/ISSUE-002-despliegue-estatico-cloudflare-pages.md`
- `docs/agents/research/RESEARCH-002-opciones-despliegue-estatico.md`
- [Cloudflare Pages — límites](https://developers.cloudflare.com/pages/platform/limits/)
- [Cloudflare Pages — redirects y proxying](https://developers.cloudflare.com/pages/configuration/redirects/)
