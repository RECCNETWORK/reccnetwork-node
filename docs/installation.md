# Instalación del nodo

## Linux x86_64

Descarga `reccnetwork-node-linux-x86_64` y `checksums.sha256` desde el release oficial `v1.1.0`. Comprueba el checksum antes de ejecutar:

```sh
sha256sum -c checksums.sha256
chmod +x reccnetwork-node-linux-x86_64
./reccnetwork-node-linux-x86_64 --version
```

El chain spec raw publicado es `chainspec/mainnet/reccnetwork-mainnet-v110.raw.json`; su génesis coincide con la red pública. Conserva el archivo en una ruta protegida e indica esa ruta al cliente con `--chain`.

## P2P

El chain spec incluye el bootnode público `/ip4/2.29.189.232/tcp/30336/p2p/12D3KooWLG3kjYJoZXLyjnrCQ7TKUX8XVPY31FhLkEg6MuEHiNkv`. Puedes usar el bootnode del chain spec o pasar esa multiaddr a `--bootnodes`. No copies como bootnode los endpoints RPC WSS ni las direcciones `127.0.0.1` internas.

## Sincronización y modo validador

Para sincronizar, configura una ruta de datos persistente con `--base-path`, abre solo los puertos P2P que necesites y mantén RPC administrativo en loopback o detrás de una red privada autenticada. Verifica `system_chain`, `chain_getBlockHash(0)`, `state_getRuntimeVersion` y el estado de sincronización antes de registrar claves de sesión.

Ejecutar un nodo no lo convierte en validador. Para operar como validador también necesitas claves de sesión bajo tu custodia, saldo RTS vinculado y una llamada `Staking.validate` aceptada; la elección se confirma en el conjunto activo de Session.

No reutilices las claves ni los directorios de datos del operador que creó el release. Nunca compartas seeds, keystores ni claves privadas.

## Instalación como validador

La guía completa para instalar Ubuntu, verificar hashes, configurar firewall/systemd, sincronizar, generar claves de sesión, vincular RTS y monitorizar/restaurar el nodo está en la [documentación pública de RECCNETWORK](https://github.com/RECCNETWORK/reccnetwork-docs/blob/main/docs/validator-operations.md). El unit systemd de ejemplo versionado está en [`ops/reccnetwork-validator.service`](../ops/reccnetwork-validator.service); cambia el nombre de nodo antes de habilitarlo y conserva RPC en localhost.
