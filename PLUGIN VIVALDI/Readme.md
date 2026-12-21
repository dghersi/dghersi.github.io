# Plugins de Vivaldi

Extensiones propias para Vivaldi / Chrome. Cada una va en su `.zip`.

## Instalación (todas, salvo rclone-gui)

1. Descarga el `.zip` y descomprímelo en una carpeta fija (no la borres: Vivaldi la lee desde ahí).
2. En Vivaldi abre `vivaldi://extensions` y activa **Modo de desarrollador**.
3. Pulsa **Cargar descomprimida** y elige la carpeta.
4. Para actualizar: reemplaza los archivos de la carpeta y pulsa **Recargar** en la extensión.

## Lista

| Zip | Versión | Qué hace |
|---|---|---|
| [escanear-pdf.zip](escanear-pdf.zip) | 2.6.0 | Guarda libros y PDF de lectura libre (visores con imágenes) como PDF con texto buscable. Modo directo, OCR en español, perfiles por sitio (exportar, importar y sincronizar desde [PERFILES ESCANEO PDF](PERFILES%20ESCANEO%20PDF/)) división por tamaño, reanudar sesión, marcadores automáticos y OCR de precisión alta. |
| [grabador-video.zip](grabador-video.zip) | 5.0.0 | Graba el video de la página en MP4, guarda automáticamente, cierra anuncios y arma descargas con yt-dlp. |
| [ruta-descargas.zip](ruta-descargas.zip) | 1.1.2 | Recuerda en qué carpeta guardar cada descarga según la página y el tipo de archivo. |
| [desbloquear-video.zip](desbloquear-video.zip) | 1.0.0 | Hace clic en el botón de los avisos y bloquea las páginas de publicidad para poder ver el video. |
| [rclone-vivaldi.zip](rclone-vivaldi.zip) | 1.0.0 | Sube enlaces, imágenes y videos a pCloud, Google Drive y Dropbox con tu rclone local. |
| [rclone-gui.zip](rclone-gui.zip) | — | Programa portable (no es extensión): interfaz para configurar rclone. Lo usa rclone-vivaldi. |

## Notas

- **escanear-pdf**: úsalo solo en documentos que tienes derecho a guardar y respetando los términos del sitio. Pide acceso a otros sitios solo si lo autorizas desde su ventana.
- **rclone**: el archivo `rclone.conf` guarda tus llaves de acceso; no lo subas a ningún repositorio público.
