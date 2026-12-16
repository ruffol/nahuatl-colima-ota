# Nahuatl Kolima — canal OTA

Repositorio de sólo actualizaciones para la app Android **Nahuatl Kolima** (`mx.colima.nahuatl`).

La app consulta `releases/latest/download/update.json`:

- `content`: versión y SHA-256 de `contenido.db` → reemplaza la BD de contenido sin reinstalar (no toca el avance del usuario).
- `app`: `version_code`, URL y SHA-256 del APK → se descarga y abre el instalador del sistema.

Cada release publica: `update.json`, `contenido.db`, `nahuatl-kolima.apk`.
El APK está firmado con la clave de depuración de la máquina que compila; para actualizar la app por OTA el APK nuevo debe firmarse con la misma clave.
