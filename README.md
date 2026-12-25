# NovaPlay prototype

Prototipo local de reproductor para fuentes autorizadas M3U/Xtream.

## Estado
- Importación M3U por URL/archivo desde el navegador.
- Filtros por TV en vivo, deporte, películas y series según metadatos disponibles.
- Integración Xtream API experimental; depende de CORS del proveedor.
- Reproducción HLS en navegador con HLS.js/native, según compatibilidad.
- Calidad máxima ajustable hasta 720p por defecto cuando el stream ofrece rendiciones.

## Seguridad y límites
- No contiene listas IPTV, cuentas, usuarios ni contraseñas.
- No guardar credenciales de proveedor en GitHub, en el HTML ni en almacenamiento compartido.
- No incluye todavía cuentas propias de usuario, base de datos, EPG/XMLTV ni exploración de temporadas/episodios.
- Solo usar fuentes autorizadas. El reproductor no retira anuncios integrados por el proveedor.
- La integración del navegador está sujeta a CORS, DRM, geobloqueo y compatibilidad del stream.

Este repositorio contiene una maqueta experimental, no una app publicada ni certificada para tiendas.
