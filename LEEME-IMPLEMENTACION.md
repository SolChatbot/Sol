# Sol · Campos de Solana — paquete actualizado

## Publicación en GitHub Pages

Este paquete está preparado para el repositorio:
https://github.com/solchatbot/Sol

La página debe publicarse desde la raíz del repositorio. Por eso `index.html`, `app.js`,
`styles.css`, `manifest.webmanifest` y `assets/` están directamente en la raíz.

1. Descomprime este ZIP.
2. Sube **el contenido** de esta carpeta al repositorio `Sol` (no subas la carpeta contenedora del ZIP).
3. Confirma que `index.html` quede en la raíz del repositorio.
4. En Settings → Pages, configura la rama y la carpeta raíz (`/(root)`) si aún no está configurado.
5. Espera a que GitHub Pages publique: https://solchatbot.github.io/Sol/

## Publicación en Cloudflare Worker

Archivo: `cloudflare-worker/worker.js`

- Modelo configurado: `gemini-3.5-flash-lite`.
- Origen GitHub Pages autorizado: `https://solchatbot.github.io`.
- Se conserva la variable secreta `GEMINI_API_KEY`; no la pegues en el código ni la compartas.

Para actualizar el Worker:
1. Abre Cloudflare → Workers & Pages → `sol-gemini-api` → Edit code.
2. Sustituye el código por el contenido de `cloudflare-worker/worker.js`.
3. Comprueba que `GEMINI_API_KEY` siga configurada en Settings → Variables and Secrets (Production).
4. Pulsa Deploy.

## Estructura principal

- `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `assets/`: frontend para GitHub Pages.
- `cloudflare-worker/worker.js`: backend de Gemini y base de conocimiento incorporada.
- `documentacion/`: documentos de referencia del proyecto.

## Nota

La URL del Worker se mantiene en `app.js`:
`https://sol-gemini-api.mariavilapaz.workers.dev/chat`

El modelo y el origen autorizado están alineados con el nuevo sitio. Después de desplegar ambos lados,
prueba el chat desde la URL pública de GitHub Pages.
