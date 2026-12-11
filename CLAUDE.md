# CLAUDE.md — El Sueño Lúcido (`sueno`)

Experiencia WebXR contemplativa en un único archivo HTML (`index.html`, Three.js embebido, sin paso de build ni bundler).

## Contratos compartidos obligatorios (`/shared/`)
Se cargan en runtime mediante `import('/shared/...')` dentro de `try/catch`:
- **`/shared/xr-kit.js` (`createSharedXRExperience`):** manos articuladas, Menú Universal, confort, audio 3D y entorno onírico.
- **`/shared/xr-permissions.js`:** botón verificador de permisos previos a entrar en VR.
- **IWER en PC (`?emulate=1`):** `index.html` incluye el bootstrap de `/shared/iwer-loader.js` antes de `</head>`. No eliminarlo ni duplicarlo.

## Reglas importantes (no romper)
- **Botón `Y` / Menú Universal:** no agregar toggles duplicados al botón `Y` del control izquierdo; dejar que `/shared/xr-kit.js` gestione la apertura/cierre del Menú Universal.
- **Iluminación y presupuesto Quest 3:** mantener `ACESFilmicToneMapping`, `SRGBColorSpace`, sombras acotadas, `renderer.xr.setFoveation(1)` y `< 120` draw calls (tope `200`) sin `EffectComposer`.
- **Estilo:** mantener la estética onírica ilustrada y la barra `.barra-hub` con el enlace de regreso al índice.

## Verificación y flujo Git
- Probá en navegador con `?emulate=1` (IWER Quest 3) y en modo 2D normal verificando `0` errores de consola.
- Usá el MCP `metavr` (`.mcp.json`) para consultar docs oficiales de WebXR / Meta Quest.
- Antes de editar: `git fetch origin && git pull --rebase`.
