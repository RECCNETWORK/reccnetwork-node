# Actualización

## Cliente del nodo

No hay todavía un binario de nodo oficial publicado aquí; no existe una versión de cliente desde la que se pueda describir una actualización concreta. No reemplaces un ejecutable activo con el runtime WASM de `binaries/`.

Cuando exista un release de cliente, el procedimiento deberá identificar las versiones de origen y destino, plataformas compatibles, checksum del binario, formato de base de datos, cambios de configuración y señales de salud esperadas. Antes de actualizar, conserva un respaldo íntegro de la base de datos y de la configuración local protegida. No subas esos respaldos ni secretos a este repositorio.

## Runtime de la red

El artefacto V109 publicado coincide con el runtime activo según la verificación documentada. No es una instrucción para volver a enviar `setCode`: instalar el mismo runtime no es una actualización. Cualquier runtime posterior requiere su propio release, revisión y procedimiento de gobierno.
