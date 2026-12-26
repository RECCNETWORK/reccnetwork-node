# Chain spec de mainnet

No se publica todavía un chain spec oficial en esta carpeta. El workspace contiene un archivo etiquetado V104, pero no se verificó como chain spec oficial vigente para distribución. No se copia ni se renombra ese archivo como si fuera una versión actual.

El hash de génesis consultado en el RPC público está en `../../releases/v1.0.0/genesis-hash.txt`. Antes de publicar un chain spec se debe comprobar que al iniciar una instancia aislada produce ese mismo hash de génesis y revisar que no incluya secretos ni configuración privada. El hash por sí solo no permite reconstruir el chain spec.
