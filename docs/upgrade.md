# Actualización

## Cliente del nodo

El cliente Linux x86_64 `v1.1.0` se publica en el release de este repositorio. Antes de actualizar, guarda un respaldo de la base de datos y la configuración local; verifica el checksum del nuevo ejecutable y consulta las notas de release. No reemplaces el ejecutable con el runtime WASM de `binaries/`.

Conserva un respaldo íntegro de la base de datos y de la configuración local protegida antes de actualizar. No subas esos respaldos ni secretos a este repositorio.

## Runtime de la red

La red informa actualmente V110. `reccnetwork-runtime-v110-presale.compact.compressed.wasm` coincide con `:code` activo por SHA-256. No vuelvas a enviar `setCode` para instalar el mismo runtime. Las actualizaciones futuras requieren su propio release y una operación de gobernanza autorizada.
