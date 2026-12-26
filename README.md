# RECCNETWORK Node

Repositorio público de distribución y verificación del nodo RECCNETWORK.

## Estado de publicación

A fecha de 2026-12-26 se publica el artefacto de runtime V109 que coincide byte a byte con el código WASM activo verificado en la red. Este archivo **no es el ejecutable del nodo** y no basta por sí solo para instalar ni operar un nodo.

Todavía no se publica aquí un binario oficial del nodo, una versión oficial del ejecutable, ni un paquete de código fuente V109 reproducible. El registro de compilación disponible declara que no se recuperó la fuente exacta que produjo V109. La fuente del workspace actual no coincide con los hashes registrados al compilarlo. Consulta [`source/README.md`](source/README.md) y las notas de [V1.0.0](releases/v1.0.0/release-notes.md).

No se debe interpretar el nombre `v1.0.0` de este directorio como versión del ejecutable del nodo. Es el primer expediente de publicación de este repositorio; no declara un release instalable del nodo.

## Verificación

- Huella del bloque génesis observada mediante `chain_getBlockHash(0)` en `https://substrate.reccnetwork.com`: [`releases/v1.0.0/genesis-hash.txt`](releases/v1.0.0/genesis-hash.txt).
- Hash SHA-256 del runtime publicado: [`releases/v1.0.0/checksums.sha256`](releases/v1.0.0/checksums.sha256).
- Notas, alcance y limitaciones: [`releases/v1.0.0/release-notes.md`](releases/v1.0.0/release-notes.md).

Para comprobar el runtime descargado desde la raíz de este repositorio:

```sh
sha256sum -c releases/v1.0.0/checksums.sha256
```

La verificación de SHA-256 confirma que el archivo descargado coincide con el hash publicado; no acredita por sí sola el origen de la fuente ni convierte el runtime en un binario ejecutable del nodo.

## Documentación

- [Instalación](docs/installation.md)
- [Actualización](docs/upgrade.md)
- [Reversión](docs/rollback.md)
- [Chain spec](chainspec/mainnet/README.md)
- [Fuente](source/README.md)

No se incluyen claves, seeds, credenciales, archivos `.env`, configuraciones privadas ni datos operativos de validadores.
