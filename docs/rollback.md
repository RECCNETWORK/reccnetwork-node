# Reversión

El cliente anterior publicado en este repositorio es el expediente documental `v1.0.0`, no un binario ejecutable. No existe aquí una versión anterior verificada del cliente ni una cadena de compatibilidad de bases de datos; no se debe inferir un comando de rollback del nodo desde ese expediente.

Para una futura reversión de cliente, usa únicamente la versión anterior identificada expresamente en las notas del release, verifica su SHA-256 y sigue las instrucciones de compatibilidad de base de datos de esa versión. Si el cliente nuevo migró datos de forma incompatible, restaura el respaldo tomado antes de la actualización en una copia de trabajo; no borres la base original hasta validar el nodo recuperado.

El runtime WASM V109 no constituye un paquete de rollback. Los cambios de runtime en una red activa requieren una decisión y transacción autorizadas; no se deben improvisar desde un procedimiento de instalación local.
