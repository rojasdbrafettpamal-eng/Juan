# danIA Game Studio — primera versión web

## Qué incluye
- Interfaz responsive para Android y escritorio.
- PWA: manifest, icono y service worker.
- Proyectos locales, editor básico de archivos HTML/CSS/JS y vista previa.
- Importación de recursos en la biblioteca (referencias locales en la sesión).
- Exportación de copia JSON al dispositivo.
- Preparador de instrucciones para IA (la IA real aún no está conectada).

## Probar
Abre `index.html` en un navegador para revisar la interfaz. Para probar instalación PWA y service worker, publica la carpeta en un hosting HTTPS estático. El modo `file://` no permite instalar la PWA.

## Publicar
Sube el contenido de esta carpeta a un hosting estático que sirva HTTPS (por ejemplo, GitHub Pages, Cloudflare Pages o Netlify). Después abre la URL en Chrome Android y usa el menú ⋮ → Instalar aplicación / Añadir a pantalla de inicio.

## Límites actuales
- Los proyectos se guardan en el almacenamiento local del navegador de este dispositivo.
- La exportación actual es JSON del proyecto; todavía no genera un ZIP completo desde la interfaz.
- No hay conexión real a un modelo de IA, base de datos remota, multijugador ni integración/compilación Unity.
- Para IA real, crea un backend y guarda la clave API como secreto del servidor. No pongas claves privadas en `app.js` ni en el navegador.
