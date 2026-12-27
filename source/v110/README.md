# Fuente RECCNETWORK V110

Este bundle conserva las modificaciones RECC sobre Polkadot SDK y el código completo de los pallets `recc-bridge` y `recc-presale`, además de identificar el commit base. El runtime Wasm generado por este source reproduce byte por byte los artefactos V110 y coincide con `:code` activo en los dos RPC. No contiene datos de operador, claves de sesión ni seeds.

## Archivos

- `reccnetwork-runtime-v110-presale-review-tracked.patch.gz`: cambios RECC en los archivos versionados del SDK base.
- `reccnetwork-runtime-v110-presale-review-untracked.tar.gz`: directorios fuente completos de los pallets RECC.
- [`binaries/reccnetwork-runtime-v110-presale.compact.compressed.wasm`](../../binaries/reccnetwork-runtime-v110-presale.compact.compressed.wasm): artefacto runtime cuyo SHA-256 coincide con el código activo de la red.

## Reconstrucción

1. Obtén Polkadot SDK y verifica el commit base `6ab53982513b24e03de15736cb45a87e5daa6919`.
2. Desde la raíz de ese checkout, aplica el patch con `gzip -dc reccnetwork-runtime-v110-presale-review-tracked.patch.gz | git apply`.
3. Extrae el tar de pallets desde la raíz del checkout con `tar -xzf reccnetwork-runtime-v110-presale-review-untracked.tar.gz`.
4. Usa Rust `1.93.0` y la versión de Cargo.lock del checkout. Con dependencias disponibles, compila `cargo build --locked --release -p reccnetwork-node`.
5. Compara el runtime generado con el SHA-256 del release y confirma que su `specVersion` sea 110. El cliente y el chain spec deben conservar el hash de génesis publicado.

Hashes de los dos archivos fuente se publican en el checksum adjunto a `v1.1.0`. El release del cliente es Linux x86_64. Se mantienen los avisos y licencias del Polkadot SDK; los pallets RECC conservan su licencia específica.
