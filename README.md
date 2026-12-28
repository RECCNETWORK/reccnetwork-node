# RECCNETWORK Node

Repositorio oficial de código y distribución del cliente de RECCNETWORK.

## Estado de red y publicación

Comprobado el 27 de diciembre de 2026: los RPC Substrate principal y alternativo informan `specVersion 110`, comparten génesis `0xb2fcd91f3a771dfe516305a6550b2d057df5e5a044c496c2fe9179881271cf6d`, y el `:code` activo coincide con el runtime V110 publicado. La preventa RTS está abierta; el detalle y calendario están en [las notas de V110](releases/v1.1.0/release-notes.md).

El release `v1.1.0` incluye el cliente Linux x86_64, el chain spec de génesis verificada, el runtime Wasm V110, checksums y el bundle de código RECC necesario para reconstruir el cliente. El WASM es el runtime ejecutado por la cadena; no es el binario del nodo.

## Conexión P2P

El chain spec v1.1.0 publica el bootnode verificado `/ip4/2.29.189.232/tcp/30336/p2p/12D3KooWLG3kjYJoZXLyjnrCQ7TKUX8XVPY31FhLkEg6MuEHiNkv`. El servicio corre como nodo full no validador, tiene su propia identidad P2P y RPC solo en loopback. No uses las direcciones loopback de validadores internos como bootnodes públicos.

## Verificación

Verifica el paquete con el archivo `checksums.sha256` adjunto al release:

```sh
sha256sum -c checksums.sha256
```

Consulta [instalación](docs/installation.md), [guía pública de validadores](https://github.com/RECCNETWORK/reccnetwork-docs/blob/main/docs/validator-operations.md), [unit systemd de ejemplo](ops/reccnetwork-validator.service), [actualización](docs/upgrade.md), [reversión](docs/rollback.md), [chain spec](chainspec/mainnet/README.md), [fuente V110](source/v110/README.md) y [notas del release](releases/v1.1.0/release-notes.md).

No se incluyen claves, seeds, credenciales, archivos `.env`, keystores ni datos operativos privados de validadores.
