Prepara un commit pequeño y atómico siguiendo Conventional Commits. Agrupa
únicamente cambios relacionados funcionalmente y usa los tipos estándar
(`feat`, `fix`, `refactor`, `chore`, `build`, `test`, `docs`).

Antes de preparar el commit comprueba que **GATE 3** ha sido aprobado por el
humano. Añade (`git add`) solo los archivos verificados en esa revisión y
revisa el diff resultante; no desees un árbol de trabajo completamente limpio:
pueden quedar cambios ajenos al commit pendiente o sin verificar.

Ejecuta `git commit` localmente con un mensaje `tipo(ámbito): descripción` y
verifica después que no hay regresiones ni secretos en lo commiteado. Tras
el commit, informa del resultado. **Nunca ejecutes `git push`, `git push
--force` ni ninguna operación que envíe cambios a remotos**: el push lo hace
exclusivamente el humano.
