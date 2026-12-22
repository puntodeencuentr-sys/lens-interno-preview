# Lens Interno

Aplicación web instalable para organizar imágenes y archivos en el dispositivo.
Los videos incluyen un reproductor de vista previa en sus tarjetas.

## Publicación

El workflow de GitHub Pages publica los archivos estáticos al hacer push a `main`.
La aplicación debe servirse desde HTTPS para instalarse como PWA y habilitar todas
las funciones del navegador.

## Privacidad

Los archivos se guardan en IndexedDB localmente. “Abrir con app del celular” usa el menú
nativo para compartir el archivo con una aplicación compatible, si el navegador lo admite.
Cada archivo se puede ocultar o mostrar de forma independiente en la galería; los ocultos
siguen apareciendo en los resultados de búsqueda.
Los videos no tienen el límite artificial de 100 MB; el espacio disponible depende del
almacenamiento que permita el navegador y el dispositivo.
Si el celular rechaza un video grande al compartirlo, la app descarga el original para
abrirlo desde Descargas o adjuntarlo manualmente en WhatsApp.
OCR, detección y traducción pueden conectar con proveedores externos.

## Publicar archivos para todos

GitHub Pages es un sitio estático: los archivos que agregues desde la app quedan privados
en ese dispositivo. Para compartir archivos con todos los visitantes:

1. Sube solo los originales que quieras hacer públicos a la carpeta `shared/` de este repositorio.
2. Edita `shared-files.json` y agrega una entrada por archivo:

   ```json
   {
     "files": [
       {
         "name": "Mi foto",
         "path": "shared/mi-foto.jpg",
         "type": "image",
         "description": "Descripción opcional"
       }
     ]
   }
   ```

3. Guarda los cambios en `main`. GitHub Pages los publicará y aparecerán en la portada.

Los formatos admitidos para vista previa son `image`, `video`, `audio` y `pdf`; otros tipos
se publican como descarga. Todo archivo en `shared/` es público y descargable.
