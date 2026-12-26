# Reversión

No se publica un binario anterior y verificado del cliente ni una cadena de compatibilidad de bases de datos; por ello no se debe inferir un comando de rollback para el nodo desde este repositorio.

Para una futura reversión de cliente, usa únicamente la versión anterior identificada expresamente en las notas del release, verifica su SHA-256 y sigue las instrucciones de compatibilidad de base de datos de esa versión. Si el cliente nuevo migró datos de forma incompatible, restaura el respaldo tomado antes de la actualización en una copia de trabajo; no borres la base original hasta validar el nodo recuperado.

El runtime WASM V109 publicado no constituye un paquete de rollback. Los cambios de runtime en una red activa requieren una decisión y transacción autorizadas; no se deben improvisar desde un procedimiento de instalación local.
