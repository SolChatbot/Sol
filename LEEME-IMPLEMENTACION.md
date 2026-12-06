# Sol · Integración de conocimiento de Campos de Solana

Esta versión parte de la interfaz del archivo `chatbot (1).zip` y conserva sus recursos visuales, tipografías, estilos, componentes y ajustes de interacción. Se incorpora la conexión con Gemini mediante Cloudflare Worker.

## Qué incluye

- `chatbot/`: interfaz web y recursos visuales.
- `cloudflare-worker/worker.js`: Worker con personalidad de marca, protocolos de comportamiento, lógica conversacional flexible y la base documental incorporada.
- `documentacion/base_conocimiento.md`: transcripción estructurada de los cinco documentos DOCX.
- `documentacion/Banco_Preguntas.xlsx`: banco de pruebas original, conservado como material de evaluación.
- Los cinco DOCX originales para consulta y trazabilidad.

## Cambios funcionales

1. La interfaz envía mensajes de texto al Worker de Cloudflare y conserva el historial reciente de conversación.
2. La información de productos, maridajes, ocasiones, precios y lanzamientos de los documentos se incorpora al contexto del Worker.
3. El Worker incluye reglas para reconocer datos ya proporcionados (maridaje, ocasión, presupuesto, gustos y vino específico), evitar preguntas repetidas y responder a seguimientos usando el contexto.
4. Las situaciones sensibles y las demás categorías del banco de pruebas se convierten en criterios de comportamiento. El Excel original permanece como herramienta para probar y registrar respuestas; no se inyectan sus cientos de preguntas como un guion rígido.
5. Los botones de cámara y galería se mantienen. Al seleccionar una imagen, Sol muestra el mensaje informativo definido. No se muestra una previsualización ni se transmite el archivo a Gemini. El Worker también rechaza cualquier contenido que no sea texto.
6. Se mantiene el uso de nombres de vinos en negrita en las respuestas de Sol.

## Despliegue

### 1. Actualizar el Worker

En Cloudflare, abre el Worker que ya utiliza Sol y reemplaza su código por `cloudflare-worker/worker.js`. Guarda y despliega.

**No cambies ni pegues la API Key en el código.** El Worker espera que siga configurada como secreto con el nombre `GEMINI_API_KEY`. Si el secreto ya existe en el Worker actual, debe conservarse.

El endpoint configurado en el frontend es:

`https://sol-gemini-api.mariavilapaz.workers.dev/chat`

La ruta de comprobación es:

`https://sol-gemini-api.mariavilapaz.workers.dev/health`

La respuesta de salud debería incluir `ok: true`.

### 2. Publicar la interfaz

Publica el contenido de la carpeta `chatbot/` en el mismo alojamiento y ruta que utiliza actualmente la versión de Sol. El Worker conserva como origen permitido `https://mariavilapaz-ops.github.io`, además de los dos orígenes locales de prueba configurados en el código.

### 3. Probar antes de darlo por terminado

- Una pregunta sencilla sobre un vino.
- Una recomendación aportando comida, ocasión y presupuesto en un solo mensaje.
- Un seguimiento como “¿y uno más económico?” para comprobar que conserva el contexto.
- Una pregunta sensible del Excel.
- Una pregunta sobre precios, comprobando que Sol aclare que son referenciales y dependen del punto de venta.
- Seleccionar una imagen desde cámara y desde galería: debe aparecer el mensaje informativo y el archivo no debe enviarse.

## Consideraciones sobre la fuente

- Los precios incluidos son los que el documento identifica como referenciales para la tienda de bodega y D&M SAIV LTDA.; pueden variar en otros puntos de venta.
- Los lanzamientos y rediseños se mantienen como información temporal del documento, no como garantía de disponibilidad actual.
- Cuando los documentos no contienen un dato, Sol debe reconocer que no dispone de información confirmada en lugar de inventarlo.
- El banco de preguntas conserva sus instrucciones originales: probar las situaciones sensibles primero y evaluar las respuestas como comportamiento, no como coincidencia literal con una frase.
