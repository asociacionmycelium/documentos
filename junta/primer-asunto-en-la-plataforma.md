# El primer asunto de la Junta en la plataforma de votaciones (P-003)

La Junta Directiva va a llevar su primer asunto real en la [plataforma de votaciones](https://github.com/asociacionmycelium/votaciones): **P-003, las licencias**, por escrito y sin sesión (art. 27.3). Es también una prueba: cada cargo lo hace solo, con su guía, y apunta dónde duda.

## Tu guía

Cada guía tiene solo tus pasos, en orden, con el enlace de cada uno, una captura de lo que vas a ver y cómo saber que ha ido bien.

| Si eres… | Tu guía | Qué te toca |
|---|---|---|
| Presidencia | [presidencia.md](primer-asunto/presidencia.md) | Abrir el asunto, votar y **visar** el acta (art. 23) |
| Vicepresidencia | [vicepresidencia.md](primer-asunto/vicepresidencia.md) | Votar |
| Secretaría-Tesorería | [secretaria-tesoreria.md](primer-asunto/secretaria-tesoreria.md) | Votar, **levantar** el acta (art. 25), guardar la copia y dar fe de las passkeys |
| Quien opera la instancia | [quien-opera.md](primer-asunto/quien-opera.md) | Preparar el borrador de la constitución y enviar la propuesta. No vota ni firma en el órgano |

Los tres cargos crean su passkey y firman la constitución de la Junta, y cualquiera de los tres puede oponerse al procedimiento escrito.

## La dirección

**https://votaciones.asociacionmycelium.org/firmar?organo=junta_directiva**

- Con `&asunto=P-003` al final, vas directamente al asunto: https://votaciones.asociacionmycelium.org/firmar?organo=junta_directiva&asunto=P-003
- Ábrela siempre **en el dispositivo donde tienes la passkey**.
- Sin passkey, la página no enseña nada del órgano.

## La propuesta

Es la de P-003 en [`pendientes.md`](pendientes.md). Quien opera la pega tal cual, sin cambiar nada:

```text
La Junta Directiva ratifica las licencias con las que la Asociación publica sus textos y su software: CC BY-SA 4.0 para los textos institucionales y AGPL-3.0-or-later para el software y la documentación que lo acompaña.
```

## El calendario

| Cuándo | Qué | Quién |
|---|---|---|
| Antes del día 0 | Comprobar que la página carga en tu dispositivo | Los tres cargos |
| Día 0 | Crear la passkey y mandar el enlace; quien opera prepara el borrador; cada cargo firma la constitución | Todos |
| Día 1 | Abrir el asunto; enviar la propuesta en seguida; mandar el correo de aviso | Presidencia y quien opera |
| Días 1 a 4 | Deliberación: 72 horas (las reglas piden al menos 48) | Los tres cargos |
| Días 4 a 7 | Votación: 72 horas (las reglas piden al menos 48) | Los tres cargos |
| Día 7 o después | El acta: la levanta la Secretaría-Tesorería y después la visa la Presidencia | Secretaría-Tesorería y Presidencia |
| Después | Cada cargo comprueba el asunto sin la plataforma y manda su hoja | Los tres cargos |

Mientras el asunto esté abierto, una versión nueva de la plataforma solo se instala después de validarla. Al instalarla, la instancia se reinicia y hay que volver a entrar con la passkey; lo registrado no cambia. El 22/12/2026 se instaló una que cambia el aspecto de la página del asunto, sin cambiar lo que se firma: las capturas de los pasos que quedan ya son de ella.

## Las reglas que aplica

Son las de [`votaciones/junta-directiva.yaml`](../votaciones/junta-directiva.yaml), con sus interpretaciones en [`votaciones/README.md`](../votaciones/README.md).

- **Oposición:** cualquier miembro puede oponerse al procedimiento escrito hasta que se cierra la votación. Con una oposición, el asunto pasa a una reunión, que convoca la Presidencia desde la misma página con al menos 48 horas de antelación (art. 21.1).
- **El voto:** a favor, en contra o abstención. Los tres cargos votan igual, y ninguno está obligado a votar, pero hacen falta dos votos (ver el quórum). **No se puede cambiar** después de firmarlo.
- **Quórum:** la Junta tiene tres miembros, y tienen que votar más de la mitad: **al menos dos**. La abstención cuenta como asistencia. Si no votan dos antes del cierre, el acta dice que no hay quórum ni acuerdo, y habría que abrir otro asunto.
- **Acuerdo:** más votos a favor que en contra (art. 21.2).
- **Empate** (por ejemplo, uno a favor, uno en contra y una abstención): la instancia abre sola una segunda votación de 48 horas, y cada cargo vuelve a votar (art. 21.3). Si el empate sigue, el acta dice que el asunto se eleva a la Asamblea General, que es quien decide. La Asamblea aún no está en la plataforma: mientras tanto, decide fuera de ella.
- **El acta:** la escribe la instancia al cerrar la votación. La levanta la Secretaría-Tesorería (art. 25) y la visa la Presidencia (art. 23). La instancia solo acepta la firma de quien tiene ese cargo.

Antes de empezar, lee también las notas «Para conocer» de P-014 en [`pendientes.md`](pendientes.md): quién ve el tráfico de la instancia y su base de datos (y, con ellos, el voto de cada cargo), y cuánto tiempo se guarda cada cosa.

## El correo de aviso

La plataforma todavía no avisa a nadie. Cuando abre el asunto, la Presidencia manda este correo a los otros dos cargos:

> Está abierto en la plataforma el asunto P-003 (licencias), por escrito y sin sesión.
> La deliberación acaba el <fecha y hora>, y la votación, el <fecha y hora>.
> Entra con tu passkey en https://votaciones.asociacionmycelium.org/firmar?organo=junta_directiva&asunto=P-003
> Si prefieres tratarlo en una reunión, puedes oponerte al procedimiento escrito hasta que se cierre la votación.

## La hoja de lo que pasó

Cada cargo rellena la suya **mientras lo hace**, no al final. **Sin datos personales**: ni nombres, ni seudónimos, ni capturas con ellos. Al terminar, se la manda a la Presidencia, que junta las tres.

| Paso | Sin ayuda / con ayuda / no lo hice | Tiempo | Dónde dudé o me equivoqué | Lo que me sobró o me faltó |
|---|---|---|---|---|
| La página carga | | | | |
| Crear la passkey | | | | |
| El borrador (quien opera) | | | | |
| Firmar la constitución | | | | |
| Abrir el asunto y la propuesta (Presidencia y quien opera) | | | | |
| La deliberación | | | | |
| El voto | | | | |
| El acta (Secretaría-Tesorería y Presidencia) | | | | |
| Comprobar el asunto | | | | |

Y al final, tres preguntas:

1. ¿Qué dice, con tus palabras, el resultado de la verificación?
2. ¿Qué harías si dijera que algo no cuadra?
3. ¿Tu guía te ha servido? ¿Qué no has entendido?

Las hojas se revisan con quien desarrolla la plataforma. Lo que salga va a las issues de [`votaciones`](https://github.com/asociacionmycelium/votaciones/issues), sin datos personales.

## Si algo no cuadra

- Si la frase de «Revisa antes de firmar» no dice lo que esperas, **no firmes**.
- Después de cada firma, la página dice «Registrado» y, al final, «Avisos: N». Es normal que haya avisos: la página de verificación los explica al final.
- Si la página no te deja hacer algo, dice por qué. Apúntalo en tu hoja. Si no lo entiendes, manda el mensaje a quien opera la instancia, sin capturas con seudónimos.
- Si «Desde tu última visita» enseña una passkey que no reconoces, avisa a la Secretaría-Tesorería, que da fe de las passkeys.
- **Si pierdes la passkey:** crea otra en «¿Es tu primera vez? Crea tu passkey», sin entrar, y manda el enlace a la Secretaría-Tesorería. Ella prepara el alta y te devuelve un enlace; lo abres en el mismo dispositivo, firmas con la nueva y le devuelves el enlace que te da. Los pasos, en la [guía de los miembros](https://github.com/asociacionmycelium/votaciones/blob/main/docs/guia-de-miembros.md#añadir-o-sustituir-tu-passkey).
- Nadie arregla nada a mano en la instancia: cualquier cambio lo detecta la verificación.

## Después

La Secretaría-Tesorería, que custodia los libros (art. 25), guarda los ficheros descargados y el libro de actas. La Presidencia apunta el resultado de P-003 en [`pendientes.md`](pendientes.md), con la referencia del acta (su SHA-256 en el libro de actas).

Las capturas de las guías son de la versión 0.12.0 de la plataforma, en una instancia de prueba con seudónimos inventados. Si la página cambia, pueden no coincidir del todo.
