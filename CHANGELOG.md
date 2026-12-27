# Changelog

## 2026-12-27 — RECCNETWORK Node v1.1.0

- Se publica el cliente Linux x86_64 `reccnetwork-node-linux-x86_64` y su checksum.
- Se publica el chain spec raw de mainnet; el hash de génesis coincide con los dos RPC públicos.
- Se publica el runtime V110 cuyo SHA-256 coincide con el `:code` activo.
- Se publica el bundle de fuente RECC V110, fijado al commit base Polkadot SDK y con los pallets `recc-bridge` y `recc-presale` completos.
- La preventa está iniciada y sus dos pagos USDT de BNB Smart Chain y Asset Hub están habilitados.
- Se incorpora al chain spec la multiaddr pública del bootnode no validador; el puerto P2P 30336 está abierto y el RPC permanece en loopback.
- Se documenta que la Wallet no ofrece retiros BNB.

## 2026-12-26 — Expediente público histórico V109

- Se publica la estructura del repositorio y la documentación de instalación, actualización y reversión.
- Se publica el runtime V109 comprimido cuya SHA-256 coincide con el `:code` activo verificado en la red.
- Se registra el hash de génesis consultado en el RPC público.
- No se declara una versión oficial del ejecutable del nodo: no se encontró un binario del nodo listo para distribuir.
- No se publica fuente V109 como fuente exacta: el snapshot que generó el runtime no se recuperó y la fuente local actual no coincide con los hashes registrados.
- No se publica todavía un chain spec como oficial: el archivo local disponible es V104 y no se verificó que sea el chain spec oficial vigente y apto para redistribución.
