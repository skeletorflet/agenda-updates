# Agenda · Actualizaciones

Feed público de versiones para iOS de **Agenda**. El código fuente se mantiene en un repositorio privado; acá solo se publican los IPA sin firmar y el manifest que consume la app.

- `latest.json`: última versión disponible, build, SHA-256 y link directo al IPA.
- `releases/Agenda-<versión>-unsigned.ipa`: instaladores arm64 sin firmar.

La app consulta `latest.json` al abrirse y, si encuentra una versión más nueva, muestra un aviso con el botón para descargar el IPA directo.

## Instalación

El IPA no está firmado. Se instala con Sideloadly, AltStore o SideStore firmándolo con una cuenta Apple, o con TrollStore en un iOS compatible. También se puede bajar desde la página del servidor local de Agenda en el iPhone.

Este repositorio se actualiza automáticamente desde el workflow de release del repositorio de código.
