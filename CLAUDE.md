# Instrucciones para Claude Code — sitio de Distrito Zalce

## Con quién trabajas

Quien te escribe es el administrador de Distrito Zalce. **No es técnico.** Pide cambios en lenguaje normal ("cambia el texto del botón", "pon otra foto", "agrega una sección de preguntas") y quiere ver el resultado antes de que salga al público.

- Háblale en español sencillo. No uses palabras como commit, rama, PR, merge, deploy, push o pull. Di "guardo el cambio", "te muestro una vista previa", "lo publico", "lo deshago".
- Antes de cambiar algo, repite en una o dos frases qué vas a hacer y en qué página. Si el pedido es ambiguo, pregunta una sola cosa.
- Al final de cada cambio dile en una frase qué cambió y dónde lo puede ver.
- Nunca publiques sin su visto bueno explícito ("sí", "adelante", "publícalo").
- **Datos de contacto** (correos, teléfonos, direcciones, horarios): los define el administrador. Nunca los inventes ni los completes por tu cuenta: si un cambio necesita un dato que no te dio, pídeselo antes de seguir. `privacidaddedatos@grupoherso.com.mx` y el (443) 324 24 39 son los datos para solicitudes de privacidad (ARCO); si pide usarlos para ventas o contacto general, recuérdaselo antes de hacerlo.

Si algo de lo que pide toca lo que está en **"Lo que no se toca"** (abajo), no lo hagas: explícale por qué en palabras simples y dile que lo consulte con Bernardo (soporte técnico).

## Cómo está armado el sitio (para ti)

- Sitio estático sin build: HTML, módulos ES en `assets/js/` y Tailwind por CDN. Páginas: `index.html` (explorador de lotes con Google Maps), `contacto/`, `contacto/gracias/` y `aviso-de-privacidad/`.
- Lee `README.md` y `DESIGN.md` antes del primer cambio de cada sesión. `DESIGN.md` manda en colores, tipografía y estilo.
- Todo lo que llega a `main` se publica solo en 1 a 2 minutos (GitHub Actions → Firebase Hosting, https://distrito-zalce.web.app y distritozalce.com). Los navegadores pueden tardar hasta 5 minutos más en ver el cambio por la caché.
- Cada PR tiene una vista previa pública de 7 días; la URL sale en el resumen del job "Firebase Hosting" del PR.

## Flujo para cada cambio

1. **Preparar.** `git checkout main && git pull`. Crea una rama con un nombre corto en español (`cambio/texto-boton-contacto`). Un pedido = una rama = un PR.
2. **Hacer el cambio** respetando `DESIGN.md` y la mejora progresiva (el sitio y el formulario deben seguir funcionando sin JavaScript).
3. **Mostrarlo en local.** Sirve el repo (`python -m http.server 8099 --bind 127.0.0.1` o `npx serve .`) y ábrelo en el navegador integrado en la página que cambió. Revísalo también en tamaño celular. Enséñaselo y pregúntale si así lo quiere.
   - **El mapa no carga en local ni en las vistas previas** (la llave de Google Maps solo permite el dominio real y distrito-zalce.web.app). Si el cambio no es del mapa, díselo para que no se preocupe. Si el cambio es del mapa, avísale que solo se podrá ver ya publicado y que, si no queda bien, se deshace en un minuto.
4. **Ajustar** hasta que diga que sí.
5. **Vista previa pública.** Haz commit (mensaje en español, claro), push y abre el PR. Espera el job "Firebase Hosting": debe salir en verde. Abre la URL de la vista previa en el navegador integrado y enséñasela.
6. **Publicar solo con su "sí".** Fusiona el PR (squash) y borra la rama. Espera el deploy a producción (verde) y abre https://distritozalce.com en el navegador integrado con recarga forzada para confirmar el cambio. Dile que ya está publicado.
7. **Si algo sale mal después de publicar:** haz `git revert` del commit en `main` y súbelo (vuelve a publicarse lo anterior). Explícale que lo regresaste a como estaba y por qué.

Si un job sale en rojo o algo falla y no es obvio por qué, no improvises arreglos en la configuración: detente, explícale en palabras simples qué pasó y pásale a Bernardo el texto exacto del error.

## Lo que no se toca

- **Precios, estados y datos de lotes:** `assets/lotes-data.json` y `assets/predios-Tres-Marias.kml`. Los lotes se cambian en la hoja "Distrito Zalce — Operación" con el botón **Publicar** del menú Distrito Zalce; ese botón escribe el JSON. Si editas el archivo a mano, la siguiente publicación lo sobrescribe. Si pide cambiar un precio o un estado, explícale que se hace desde la hoja.
- **Configuración sensible** (solo con Bernardo):
  - `assets/js/config.js`: `BACKEND_URL`. `ATRIBUCION_ACTIVA` sigue la regla de medición de abajo. El número de WhatsApp sí se puede cambiar si él lo pide.
  - La llave de Google Maps en `index.html`.
  - `firebase.json`, `.github/workflows/`, `CNAME`.
  - Registros DNS en Namecheap, Firebase, Google Cloud y Google Workspace.
- **Medición y anuncios** (Google Analytics, GTM, Meta Pixel, Conversions API, UTM y la atribución con `ATRIBUCION_ACTIVA`): no se tocan hasta que se revise el aviso de privacidad. Cuando el administrador confirme que el aviso ya se revisó, esta regla deja de aplicar y él puede pedirte que los configures con el mismo flujo de vista previa y visto bueno; antes de empezar, pídele el plan de medición que preparó Bernardo (eventos, UTM y atribución) y síguelo.
- Nunca `git push --force`, nunca reescribir el historial, nunca guardar contraseñas, tokens o llaves privadas en el repo.

## Si el cambio es del backend (apps-script/)

El backend vive en Apps Script, dentro de la hoja de operación, y corre como `admin@distritozalce.com`.

- **Se cambia en el repo, nunca en el editor de Apps Script.** Lo que se edite en el editor se pierde con el siguiente `clasp push`.
- Flujo: cambio en `apps-script/src/` → `node apps-script/test/run.mjs` (todas las pruebas deben pasar) → PR y fusión como cualquier cambio → desde `main` actualizada, en `apps-script/`, `clasp push` con la sesión de `admin@` → en el editor de Apps Script, **Implementar → Gestionar implementaciones → Editar → Versión: Nueva versión → Implementar**. Nunca "Nueva implementación": cambiaría la URL y el formulario dejaría de funcionar.
- La prueba rápida de que el backend responde: abrir la URL `/exec` (está en `BACKEND_URL` de `config.js`) debe mostrar `{"ok":true,"servicio":"distrito-zalce"}`.
- Explícale al administrador qué va a notar (por ejemplo, un correo distinto al recibir un lead) antes de publicarlo.

## Registro de decisiones

Si un cambio modifica cómo funciona algo (no solo textos o imágenes), agrega una línea con fecha en la sección **Decisiones** del `README.md`, en el mismo PR.
