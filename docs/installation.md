# Instalación del nodo

## Estado actual

No hay en este repositorio un ejecutable oficial del nodo, una versión compatible del cliente ni un chain spec verificado para instalar mainnet. Por tanto, este documento no ofrece comandos de instalación que puedan confundirse con un procedimiento operativo aprobado.

El archivo WASM V109 publicado es el runtime de la cadena; no ejecuta un nodo por sí solo. No lo copies al lugar del binario del cliente ni lo uses como argumento de arranque.

## Antes de operar un nodo

Espera a que un release futuro publique el ejecutable por plataforma, su versión, SHA-256, chain spec oficial con hash de génesis coincidente, requisitos de sistema y comandos de instalación probados. Descarga artefactos únicamente desde este repositorio oficial y comprueba los checksums publicados.

No uses configuraciones, claves, seeds, archivos `.env` o respaldos pertenecientes a validadores activos. La configuración de un nodo público deberá generarse localmente siguiendo la documentación del release que la acompañe.
