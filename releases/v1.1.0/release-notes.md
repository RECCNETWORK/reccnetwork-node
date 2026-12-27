# RECCNETWORK Node v1.1.0 — 2026-12-27

## Incluye

- Cliente oficial Linux x86_64 `reccnetwork-node-linux-x86_64`.
- Chain spec raw de mainnet con hash de génesis verificado contra ambos RPC públicos.
- Runtime `reccnetwork-runtime-v110-presale.compact.compressed.wasm`, `specVersion 110`. Su SHA-256 coincide con el valor `:code` activo en `wss://substrate.reccnetwork.com` y `wss://substrate2.reccnetwork.com`.
- Bundle de fuente RECC V110 fijado al commit base Polkadot SDK y los dos pallets RECC completos.
- Archivo `checksums.sha256` para verificar los artefactos distribuidos.

El ejecutable informa `reccnetwork-node 1.1.0-6ab53982513`; la referencia de compilación es el commit base Polkadot SDK `6ab53982513b24e03de15736cb45a87e5daa6919` más el bundle de cambios RECC incluido.

## Estado confirmado

La cadena pública y el cliente local responden como `RECCNETWORK`, con génesis `0xb2fcd91f3a771dfe516305a6550b2d057df5e5a044c496c2fe9179881271cf6d` y runtime V110. La preventa RTS está abierta desde 2026-12-27 12:14:42 UTC; tiene habilitados los pagos USDT de BNB Smart Chain y Asset Hub y mantiene 50.000.000 RTS en escrow para cinco lotes.

El vault BNB acepta depósitos. El pago BNB habilitado en el pallet de preventa no implica que existan retiros BNB de RECC Wallet; esa ruta no está disponible.

## Conexión de validadores

El chain spec incluye el bootnode público `/ip4/2.29.189.232/tcp/30336/p2p/12D3KooWLG3kjYJoZXLyjnrCQ7TKUX8XVPY31FhLkEg6MuEHiNkv`. El host escucha TCP 30336 y permite ese puerto en el firewall. Es un nodo full no validador, separado de las claves de sesión. El RPC del bootnode permanece limitado a loopback.

Este release no expone RPC de administración públicamente ni contiene claves de operador. Los validadores generan y mantienen sus propias claves.
