# Expediente v1.0.0 — 2026-12-26

**Referencia histórica:** el estado actual de la red es V110. Consulta el [release v1.1.0](../v1.1.0/release-notes.md) para el cliente y runtime actuales.

Este expediente inicial del repositorio **no es un release instalable del ejecutable del nodo**. `v1.0.0` identifica este expediente documental, no una versión de cliente/node.

## Artefacto incluido

`binaries/reccnetwork-runtime-v109.compact.compressed.wasm` es el runtime V109 comprimido. El registro local de verificación consigna que sus bytes coinciden con el `:code` activo de RECCNETWORK y reporta `specVersion` 109. SHA-256: `36b48292597ade51585efd0980bbead0481b8657f667cfd55d988ce7ec9d6510`.

Este WASM es código de runtime para una actualización de runtime compatible; no es un ejecutable de nodo, no incluye configuración para arrancar un nodo y no debe usarse como si fuera el binario del cliente. El hash verifica identidad del artefacto, no prueba que exista una fuente reproducible.

## Fuente y reproducibilidad

El registro V109 disponible marca la reconciliación de fuente como no resuelta: los archivos fuente actuales difieren de los hashes registrados al compilar V109 y no se recuperó el snapshot exacto. Por eso este expediente no atribuye el runtime a la fuente actual ni la presenta como fuente oficial de V109.

## Chain spec y hash de génesis

Se registra el hash de génesis observado en RPC público. No se incluye un chain spec: el archivo local disponible está identificado como V104 y no se verificó como chain spec oficial vigente y adecuado para publicación. El hash de génesis no sustituye al chain spec.

## Contenido excluido

No se incluyen binarios de nodos activos, claves, seeds, credenciales, archivos `.env`, configuración privada, endpoints internos ni información de acceso de validadores.
