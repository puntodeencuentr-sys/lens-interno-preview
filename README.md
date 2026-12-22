# Lens Interno

Aplicación web instalable para organizar imágenes y archivos en el dispositivo.

## Publicación

El workflow de GitHub Pages publica los archivos estáticos al hacer push a `main`.
La aplicación debe servirse desde HTTPS para instalarse como PWA y habilitar todas
las funciones del navegador.

## Privacidad

Los archivos se guardan en IndexedDB localmente. La búsqueda de aplicaciones compatibles
consulta Google solo con el tipo de archivo; no sube el archivo. El proveedor que elijas
podría pedirte que cargues el original. OCR, detección y traducción pueden conectar con
proveedores externos.
