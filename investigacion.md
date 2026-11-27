# Informe de Investigación y Recuperación de Configuración

* **Alumno:** Yerobe Fernández Fuentes
* **Módulo:** Servicios en Red - 2.° SMR

## 1. Problema detectado
El departamento de seguridad detectó que el cortafuegos del servidor web (`servidor.conf`) se encontraba desactivado (`firewall=no`), comprometiendo la política de seguridad de la empresa.

## 2. Comandos de Git utilizados en la investigación
* `git log --oneline` -> Para visualizar el historial resumido de commits.
* `git show 1466ad2` -> Para inspeccionar los cambios introducidos en el commit que desactivó el cortafuegos.
* `git diff` -> Para comparar las diferencias entre versiones del archivo de configuración.
* `git checkout 0eb5b4b -- servidor.conf` -> Para recuperar temporalmente la versión anterior correcta del archivo.

## 3. Identificador del commit incorrecto
* **Hash del error:** `1466ad2` (correspondiente al mensaje *"Actualizacion de seguridad"*).

## 4. Versión anterior recuperada mediante checkout
* Se recuperó la versión correspondiente al commit `0eb5b4b` (*"Cambio de puerto"*), donde el parámetro `firewall` estaba configurado correctamente como `si`.

## 5. Cambios que debían conservarse
Para no perder el trabajo realizado por otros compañeros en días posteriores, debían mantenerse obligatoriamente:
* El puerto del servidor en `8080`.
* La página principal actualizada (`inicio.html`).
* El límite de conexiones añadido (`max_conexiones=100`).

## 6. Solución definitiva
Se restauró el archivo de trabajo, se reactivó manualmente la línea de seguridad (`firewall=si`) manteniendo el resto de mejoras válidas, y se registró un nuevo commit de corrección (`edcb93c` - *"Correccion de configuracion de seguridad"*).

## 7. Utilidad de Git para la administración de sistemas
Git permite registrar cada cambio realizado en los archivos de configuración de forma estructurada, facilitando la auditoría de errores, la localización exacta de quién o cuándo se introdujo un fallo, y la capacidad de revertir o recuperar estados anteriores sin perder las mejoras posteriores.