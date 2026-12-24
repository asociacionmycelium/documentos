# CLAUDE.md — documentos institucionales de la Asociación Mycelium

Repositorio **público** con el manifiesto y los estatutos (CC BY-SA 4.0). La plataforma de transparencia vive en el repositorio `transparencia`.

## Reglas
- Solo texto. Nunca PDF firmados, el acta fundacional ni certificados de firma (contienen nombres, DNI y domicilios).
- Hasta la inscripción en el Registro Nacional de Asociaciones no se publican datos de socios.
- El domicilio social solo aparece en el art. 7 de `estatutos.md`.
- Cada cambio de los Estatutos va en un commit propio con el motivo y el acuerdo de la Asamblea (art. 47).
- `manifiesto.md`: tono cercano, nada comercial, sin justificarse.
- `junta/`: lo que surja para la Junta se apunta en `junta/pendientes.md` con su origen y el artículo de los Estatutos que lo ampara. Solo cargos, nunca nombres. Cita artículos solo después de comprobarlos en `estatutos.md`.

## Antes de cada push (obligatorio)
1. Invoca el subagente `revisor-publicacion` con el rango que se va a subir (`git log origin/main..HEAD`; en el primer push, todo el árbol). Si devuelve BLOQUEAR, corrige antes de seguir.
2. El hook `pre-push` (`scripts/guardia.sh`) se ejecuta solo. No lo saltes con `--no-verify`.

## Cómo entra un cambio en `main`
Todo cambio va en una rama y entra por pull request con squash; el push directo a `main` falla. La página solo se publica si el cambio pasa la puerta de firmas de `transparencia` (D50), así que:
1. Todos los commits de la rama van firmados por una clave de `transparencia/web/firmantes`. Compruébalo antes de unir: `git -c gpg.ssh.allowedSignersFile="$(realpath ../transparencia/web/firmantes)" log origin/main..HEAD --format='%h %G? %s'` (`G` = firmado por una de esas claves; `../transparencia`, al día).
2. El asunto del squash acaba en `(#N)`, el número del pull request.
3. No uses «Update branch»: añade un commit que firma GitHub. Si la rama se queda atrás, ponla al día en local, con commits firmados.
4. Los pull requests de Dependabot no se unen tal cual: rehaz el cambio en una rama con commits firmados.

Si un squash no cumple esto, la página deja de publicarse, y no se arregla con otro commit. Detalle: «El squash de un pull request» en [`web/README.md`](https://github.com/asociacionmycelium/transparencia/blob/main/web/README.md) de `transparencia`.
