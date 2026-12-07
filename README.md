# Armoni MP3

Reproductor de música y vídeo para Android, con modos MP3 y MP4, interfaz moderna y retro, voz sin conexión y efectos de pantalla.

## Descargar e instalar

**[Descargar Armoni para Android](https://github.com/ManuelPerezIbarra/Armoni-MP3/releases/latest/download/Armoni-MP3.apk)**

Necesita Android 11 o posterior y un dispositivo ARM64. La versión 1.2.101 ocupa 297,24 MB (283,47 MiB). Se recomienda descargarla por Wi-Fi.

Abre el APK descargado e instálalo. Android puede pedir que autorices la instalación desde el navegador o desde Archivos. No necesitas una cuenta de GitHub. Si ya tienes Armoni, instala encima de la versión anterior para conservar la biblioteca y los ajustes.

## Primera apertura y carpeta

Elige una carpeta del almacenamiento del teléfono o crea una con el nombre que quieras. Pulsa «Usar esta carpeta» y «Permitir». Armoni prepara automáticamente sus subcarpetas. El aviso de privacidad que Android muestra en la raíz del almacenamiento no impide seleccionar una subcarpeta.

La versión 1.2.99 retira la exigencia de un nombre y una ubicación exactos, conserva el permiso concedido y permite reintentar la preparación sin crear otra carpeta. Si una versión anterior dejó un permiso reconocido, puede recuperarlo. El usuario ha confirmado que ya puede autorizar la carpeta del Xiaomi 17.

Desde la versión 1.2.98 no se solicita acceso a las notificaciones de otras aplicaciones. Si Play Protect bloqueó la 1.2.97, descarga el archivo nuevo. Mantén Play Protect activado; si vuelve a bloquearlo, comunica el texto exacto del aviso.

## Importar desde Spotify

En Ajustes → Importar colección → Importar de Spotify:

1. Pulsa «Obtener mis listas de Spotify». En [Exportify](https://exportify.app/), entra con tu cuenta de Spotify y pulsa «Exportar todo» / Export All.
2. Vuelve a Armoni, pulsa «Elegir archivo descargado de Spotify» y selecciona el ZIP o CSV de Descargas. No hace falta descomprimirlo.

Armoni importa las listas y ofrece descargar juntas las canciones que falten. Las exportaciones contienen referencias a canciones, no sus archivos de audio. Los índices «Biblioteca musical» o «Todas las canciones» de la carpeta Colecciones describen tu biblioteca de Armoni; no son una exportación de Spotify. La versión 1.2.100 los reconoce y ayuda a elegir el archivo correcto.

Exportify es el nombre del servicio gratuito complementario. El acceso a Spotify y la selección del archivo requieren la intervención del usuario; abrir la web no significa que la importación ya haya terminado.

## Identificar música

La oreja aparece sin tachar y en rojo si falta Shazam. Al pulsarla, ofrece instalarlo o abrirlo. Identifica la canción allí y pulsa Compartir → Armoni. Armoni prepara la búsqueda de esa canción en MP3 o MP4, sin iniciar una descarga automáticamente y sin leer notificaciones de otras aplicaciones.

## Android Auto

La versión 1.2.101 incorpora la biblioteca de música y audiolibros para Android Auto: canciones, artistas, álbumes, géneros, carpetas, listas, favoritos e historial; portadas disponibles; anterior/siguiente de canción y de capítulo; continuación del audiolibro desde el punto guardado.

El APK firmado ha superado 288 comprobaciones en Android de conexión, biblioteca, portadas y reproducción. La prueba en el coche físico está pendiente. La disponibilidad de aplicaciones instaladas fuera de Google Play depende de la configuración de Android Auto.

## Actualizaciones

Desde la versión 1.2.97, Armoni consulta su canal de actualizaciones y puede descargar las nuevas versiones en segundo plano. No hace falta que te envíen otro APK por mensajería. Android puede pedir que autorices a Armoni como instalador o que confirmes una instalación; la instalación totalmente silenciosa depende del sistema y del dispositivo.

El enlace de descarga siempre ofrece la última versión publicada. También puedes consultar las [versiones y sus cambios](https://github.com/ManuelPerezIbarra/Armoni-MP3/releases).

El canal publica únicamente la aplicación y sus datos de versión e integridad. No envía bibliotecas musicales, vídeos personales, colecciones ni copias de seguridad de los usuarios.

## Integridad

Cada versión incluye `actualizacion.json` y `SHA256SUMS.txt`. Armoni comprueba el tamaño, SHA-256, paquete, versión y firma antes de instalar una actualización.
