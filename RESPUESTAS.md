# Respuestas de la prueba práctica individual

## a. ¿Qué diferencia hay entre fork, clone y rama?

- **Fork:** Es una copia de un repositorio ajeno que se guarda en mi propia cuenta de GitHub para poder trabajar sobre él sin modificar el repositorio original.
- **Clone:** Es descargar un repositorio desde GitHub a mi computador para trabajar de forma local.
- **Rama:** Es una línea de trabajo independiente dentro del mismo repositorio que me permite hacer cambios o nuevas tareas sin dañar la rama principal (`main`).

## b. ¿Cuándo se usa `git revert` y cuándo `git reset --soft`?

- **`git revert`:** Se usa cuando el commit ya se subió a GitHub, porque crea un commit nuevo que deshace el cambio anterior sin borrar ni reescribir el historial compartido.
- **`git reset --soft`:** Se usa cuando el commit todavía es local y no se ha hecho `push`, porque devuelve la rama al commit anterior pero conserva los cambios en el área de preparación para corregirlos o completarlos.

## c. Si un proyecto está en la versión 1.2.0, ¿qué versión sigue si se agrega una funcionalidad? ¿Y si se corrige un error?

- Si se agrega una nueva funcionalidad (compatible con lo que ya existe), sigue la versión **1.3.0** (cambia el segundo número, MINOR).
- Si se corrige un error sin agregar funcionalidades nuevas, sigue la versión **1.2.1** (cambia el tercer número, PATCH).

## d. ¿Para qué sirve un pull request y por qué debe revisarlo otra persona?

- Un pull request sirve para proponer los cambios hechos en una rama antes de fusionarlos con `main`.
- Debe revisarlo otra persona para encontrar posibles errores, validar que se cumpla el estándar del proyecto y evitar que el código con fallos llegue a la rama principal.

## e. ¿Qué tipo de archivos no se deben subir a un repositorio y cómo se evita?

- No se deben subir archivos con datos sensibles o privados (como archivos `.env`, contraseñas, llaves o tokens), ni archivos temporales, logs o carpetas pesadas de dependencias (como `node_modules`).
- Se evita agregando esos archivos o patrones en el `.gitignore` y revisando con `git status` antes de hacer `git add` y `git commit`.
