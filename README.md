# Teji.lab — canal de actualizaciones

Este repositorio es el canal de actualizaciones de **Teji.lab**, el hub
instalador de las apps creativas de Teji (Teji.draw, Teji.fonts, Teji.edit
y Teji.video).

- `manifest.json` lista la última versión de Teji.lab y de cada app, con
  su huella sha256 y tamaño. La app lo comprueba al abrir y avisa en la
  campanita si hay algo nuevo.
- `apk/` contiene las APK codificadas en base64 (archivos `.apk.b64`);
  Teji.lab las decodifica, verifica el sha256 de la APK resultante y solo
  entonces ofrece instalarla, con la confirmación de Android de siempre.

Para publicar una versión nueva: subir la APK nueva en `.b64` y actualizar
su entrada en `manifest.json` (versionName, versionCode, sha256 y size).
