# Chain spec de mainnet

`reccnetwork-mainnet-v110.raw.json` es un chain spec raw de génesis, publicado con el release `v1.1.0`. El nombre del archivo identifica el release de cliente; los datos de génesis se verificaron contra el RPC público el 27 de diciembre de 2026.

- Hash de génesis esperado: `0xb2fcd91f3a771dfe516305a6550b2d057df5e5a044c496c2fe9179881271cf6d`.
- SHA-256 del archivo: `99772289a67fd32a544ae6c133266f127b08a7943a2de8d34e78068bfb4d43a3`.
- `bootNodes`: `/ip4/2.29.189.232/tcp/30336/p2p/12D3KooWLG3kjYJoZXLyjnrCQ7TKUX8XVPY31FhLkEg6MuEHiNkv`.

El bootnode es un nodo full separado, conectado a la red, no validador y con el RPC accesible solo por loopback. El puerto P2P TCP 30336 está permitido en el firewall del host.

El archivo contiene parámetros públicos de génesis, no claves privadas de sesión. Cada operador genera y protege sus propias claves de validador.
