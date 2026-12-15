# El primer asunto de la Junta en la plataforma de votaciones, paso a paso

Esta guía es para los tres cargos de la Junta Directiva: la Presidencia, la Vicepresidencia y la Secretaría-Tesorería. Lleva un asunto real, **P-003** (las licencias), de principio a fin en la [plataforma de votaciones](https://github.com/asociacionmycelium/votaciones): las passkeys, la constitución de la Junta, la apertura, la votación, el acta y la comprobación. Es también una prueba: la hacemos solos, sin ayuda, y apuntamos dónde dudamos (paso 11).

Las reglas que aplica la plataforma están en [`votaciones/junta-directiva.yaml`](../votaciones/junta-directiva.yaml), y sus interpretaciones en [`votaciones/README.md`](../votaciones/README.md). Las guías genéricas de la plataforma explican cada papel con más detalle: [quien vota](https://github.com/asociacionmycelium/votaciones/blob/main/docs/papeles/vota.md), [quien levanta o visa el acta](https://github.com/asociacionmycelium/votaciones/blob/main/docs/papeles/acta.md), [quien da fe de las passkeys](https://github.com/asociacionmycelium/votaciones/blob/main/docs/papeles/da-fe.md), [quien opera la instancia](https://github.com/asociacionmycelium/votaciones/blob/main/docs/papeles/opera.md) y la [guía de los miembros](https://github.com/asociacionmycelium/votaciones/blob/main/docs/guia-de-miembros.md).

## 0. Qué hacemos y cuánto dura

- **El asunto:** P-003, de tipo `acuerdo`, por escrito y sin sesión (art. 27.3). Va solo, antes que el lote del [borrador del orden del día](AAAA-MM-DD-orden-del-dia.md). Su propuesta, la de P-003 en [`pendientes.md`](pendientes.md):

  ```text
  La Junta Directiva ratifica las licencias con las que la Asociación publica sus textos y su software: CC BY-SA 4.0 para los textos institucionales y AGPL-3.0-or-later para el software y la documentación que lo acompaña.
  ```

- **Quién hace qué:**

  | Cargo | Qué le toca |
  |---|---|
  | Presidencia | Abre el asunto, vota y **visa** el acta (art. 23) |
  | Vicepresidencia | Vota |
  | Secretaría-Tesorería | **Levanta** el acta (art. 25) y da fe de las passkeys. Vota si quiere |

  Los tres firman la constitución, y cualquiera de los tres se puede oponer al procedimiento escrito.

  **Quien opera la instancia** prepara el borrador de la constitución y envía la propuesta (pasos 3 y 5). Opera con una passkey propia, que no entra en la constitución. Si además es uno de los cargos, firma como miembro con otra passkey (paso 2).

- **El calendario orientativo:**

  | Cuándo | Qué |
  |---|---|
  | Antes del día 0 | Cada cargo comprueba que la página le carga (paso 1) |
  | Día 0 | Passkeys y constitución (pasos 2 a 4) |
  | Día 1 | Apertura, propuesta y aviso (pasos 5 y 6) |
  | Días 1 a 4 | Deliberación: 72 horas (las reglas piden al menos 48) |
  | Días 4 a 7 | Votación: 72 horas (las reglas piden al menos 48) |
  | Día 7 o después | El acta: la levanta la Secretaría-Tesorería y la visa la Presidencia (paso 9) |
  | Después | Cada cargo comprueba el asunto sin la plataforma (paso 10) y se junta la hoja (paso 11) |

  Mientras el asunto esté abierto, no se instala ninguna versión nueva de la plataforma en la instancia.

## 1. Antes de empezar (cada cargo)

1. Lee las notas «Para conocer» de P-014 en [`pendientes.md`](pendientes.md). Dicen quién ve el tráfico de la instancia y su base de datos (y, con ellos, el voto de cada cargo), qué reglas aplica la plataforma y cuánto tiempo se guarda cada cosa.
2. Quien opera la instancia te manda por correo su enlace. Esa dirección no se escribe en este repositorio. Ábrelo **en el dispositivo donde vas a tener la passkey** (el móvil o el ordenador), desde la red que vas a usar.
3. Comprueba que se ve la página «Firmar en el órgano». Si te sale una comprobación de seguridad que no pasa, o la página no carga, avisa a quien opera la instancia **antes del día 0**.
4. Si quieres, comprueba que la página es la publicada: al final, en «Otras cosas», abre «Cómo comprobar que esta página es la publicada».

## 2. Crear la passkey (cada cargo)

**Qué es una passkey.** Es la llave con la que entras en la plataforma y firmas. No es una contraseña: no la escribes ni la recuerdas. La guarda tu dispositivo, y para usarla lo desbloqueas como siempre, con la huella, la cara o el PIN. Nadie más puede usarla, tampoco quien opera la instancia. A la plataforma solo llega su parte pública, que sirve para comprobar tus firmas.

**Antes de crearla:**
- Elige **un dispositivo**, el que vas a usar para votar: el móvil es lo más cómodo. Desde ese momento, entras y firmas siempre desde él.
- Ese dispositivo tiene que tener bloqueo de pantalla (huella, cara, PIN o patrón) y un navegador al día.
- La passkey vale **solo para esta instancia**. Si alguna vez creaste otra en una instancia de prueba, aquí no sirve: crea una nueva.

**Cómo se crea:**

1. Abre el enlace de la instancia en ese dispositivo y pulsa «¿Es tu primera vez? Crea tu passkey».
2. Escribe tu **seudónimo**: corto, que los demás reconozcan, **sin tu nombre real ni tu cargo**. Por ejemplo, una palabra o un apodo que solo la Junta asocie contigo. Sale en la lista de quien vota, en cada voto, en el acta y en los ficheros que cualquiera puede descargar. Después de la constitución no se puede cambiar.
3. Pulsa «Crear la passkey». El dispositivo te pide la huella, la cara o el PIN.
   - Si te pregunta **dónde guardarla**, elige el propio dispositivo o su gestor de contraseñas (el de tu cuenta del móvil). Así, si cambias de móvil, la passkey pasa al nuevo con tu cuenta.
   - Si te enseña un **código QR** o te pide otro dispositivo, cancela: quiere guardarla en otro aparato. Vuelve a abrir el enlace en el dispositivo en el que la quieres.
   - Si da un error, apúntalo en tu hoja (paso 11) y vuelve a probar. Si sigue fallando, avisa a quien opera la instancia.
4. La página te enseña un enlace. Pulsa «Copiar el enlace» o «Compartir» y mándaselo a quien opera la instancia por correo o por mensaje. El enlace lleva tu seudónimo y la parte pública de la passkey: no da acceso a nada, y no es secreto.
5. **No borres la passkey** del dispositivo ni de tu gestor de contraseñas. Si la pierdes, el paso 12 dice qué hacer.

**Hasta que tu passkey esté en el borrador, no puedes entrar.** Si pulsas «Entrar con mi passkey» antes de que quien opera ponga tu passkey en el borrador, la página dice que la instancia no conoce esa passkey. Es normal: espera a su aviso (paso 3).

**Si quien opera la instancia es uno de los cargos**, crea aquí una passkey de miembro **distinta** de la que usa para operar. La de operar no puede entrar en la constitución: lo que lleve su autenticador quedaría en el registro, en los votos y en el acta. Para entrar, la página deja elegir en «Con qué passkey».

## 3. El borrador de la constitución (quien opera la instancia)

1. Entra con la passkey de operar: «Con qué passkey» → «Entrar con mi passkey».
2. Abre cada enlace recibido. La página pone cada uno en una fila de «Preparar el borrador» (en «Constituir el órgano»). También se puede pegar el enlace en su fila.
3. En cada fila, elige el cargo (`presidencia`, `vicepresidencia` o `secretaria_tesoreria`) y marca que vota. Los tres votan.
4. **Comprueba con cada cargo, por teléfono o en persona, que el seudónimo de su fila es el suyo.** Después, la composición solo cambia con un cambio firmado.
5. Pulsa «Preparar la constitución». Quien opera no la firma: la firma cada miembro.
6. Avisa a los otros dos cargos de que el borrador está listo.

## 4. Firmar la constitución (cada cargo, con su passkey de miembro)

1. «Entrar con mi passkey».
2. En «Constituir el órgano», lee el borrador: los tres seudónimos, sus cargos y que votan.
3. Pulsa «Preparar mi firma» y, en «Revisa antes de firmar», lee la frase.
4. Si dice lo que esperas, pulsa «Firmar con mi passkey».

Con la tercera firma, la Junta queda constituida y la página ofrece «Abrir un asunto o firmar en él».

## 5. Abrir el asunto (la Presidencia) y enviar la propuesta (quien opera)

**La apertura, con la passkey de miembro:**

1. Entra con la passkey de miembro. En «Abrir un asunto o firmar en él», escribe `P-003` y pulsa «Ir al asunto». Un identificador no se puede volver a usar: si hubiera que repetir el asunto, sería `P-003-2`.
2. En «Abrir el asunto»:
   - Título: «Licencias de los textos y del software (P-003)».
   - Tipo de asunto: `acuerdo`.
   - «La deliberación acaba el»: 72 horas después de ahora.
   - «La votación acaba el»: 72 horas después del fin de la deliberación.
   - Revisa el censo: tienen que salir los tres cargos.
3. Pulsa «Preparar la apertura», lee la frase y firma.

**La propuesta, en seguida, con la passkey de operar:**

4. Quien opera la instancia entra con la passkey de operar (si acaba de abrir el asunto con la de miembro, pulsa antes «Salir») y va a `P-003`.
5. En «Enviar la propuesta», pega el texto literal del paso 0, sin cambiar nada, y pulsa «Enviar la propuesta».

**Sin propuesta, la votación no se abre.** Al acabar la deliberación, la instancia abre la votación sobre la última versión que tenga. Si no tiene ninguna, el asunto se queda parado.

## 6. Avisar (la Presidencia)

La plataforma todavía no avisa a nadie. La Presidencia manda un correo a los otros dos cargos, por ejemplo:

> Está abierto en la plataforma el asunto P-003 (licencias), por escrito y sin sesión.
> La deliberación acaba el <fecha y hora>, y la votación, el <fecha y hora>.
> Entra con tu passkey en <enlace de la instancia> y escribe P-003 en «Abrir un asunto o firmar en él».
> Si prefieres tratarlo en una reunión, puedes oponerte al procedimiento escrito hasta que se cierre la votación.

## 7. La deliberación (cada cargo)

1. Entra y ve a `P-003`. «Lo que te toca» te dice qué hacer en cada momento.
2. Lee la propuesta. Las dudas se hablan por el canal habitual de la Junta.
3. Si el texto cambia, quien opera la instancia envía la versión nueva («Enviar la propuesta») **antes de que acabe la deliberación**. Se vota la última versión.
4. **Si alguien se opone** («Oponerme al procedimiento escrito»), el asunto pasa a una reunión. La Presidencia la convoca desde la misma página, en «La sesión» (ver [Convocar la reunión](https://github.com/asociacionmycelium/votaciones/blob/main/docs/guia-de-miembros.md#convocar-la-reunión)), con al menos 48 horas de antelación (art. 21.1).

## 8. La votación (cada cargo)

La instancia abre la votación sola cuando acaba la deliberación (puede tardar un minuto).

1. Entra y ve a `P-003`. En «Qué quieres firmar», elige «Votar».
2. Lee el texto que enseña la página encima del voto: tiene que ser el que se ha deliberado.
3. Elige a favor, en contra o abstención, y pulsa «Ver lo que vas a firmar».
4. En «Revisa antes de firmar», la frase tiene que decir tu seudónimo y tu voto. Pulsa «Firmar con mi passkey».

**El voto no se puede cambiar** después de firmarlo: así lo dicen las reglas de la Junta.

**El quórum:** la Junta tiene tres miembros, y hace falta que voten más de la mitad, **al menos dos** (la abstención cuenta como asistencia). Si no votan dos antes del cierre, el acta dice que no hay quórum ni acuerdo, y habría que abrir otro asunto. **El acuerdo** sale con más votos a favor que en contra (art. 21.2 y la interpretación de [`votaciones/README.md`](../votaciones/README.md)).

**Si hay empate** (por ejemplo, uno a favor, uno en contra y una abstención), la instancia abre sola una segunda votación de 48 horas, y cada cargo vuelve a votar (art. 21.3). Si el empate sigue, el acta dice que el asunto se eleva a la Asamblea General, que es quien decide. La Asamblea aún no está en la plataforma: mientras tanto, decide fuera de ella.

## 9. El acta (la Secretaría-Tesorería y la Presidencia)

Al cerrarse la votación, la instancia hace el recuento y escribe el acta.

1. **La Secretaría-Tesorería la levanta:** entra, ve a `P-003` y elige «Firmar el acta». Lee el texto entero. La página marca «quien la levanta». Firma.
2. **Después, la Presidencia la visa:** igual, con su passkey de miembro. La página marca «quien la visa».

Con las dos firmas, el acta queda visada y entra en el libro de actas de la Junta («El libro de actas», en la página).

## 10. Comprobar el asunto sin la plataforma (cada cargo, sin ayuda)

1. En «Guardar una copia», descarga los ficheros: el asunto, el acta, el registro del órgano y tus justificantes.
   La Secretaría-Tesorería, que custodia los libros (art. 25), guarda su copia de estos ficheros y del libro de actas («Descargar el libro (JSON)»).
2. Quien opera la instancia os manda la página de verificación (`verificar.html`), con su SHA-256 publicado. Ábrela en el navegador: funciona sin conexión.
3. Elige los ficheros descargados, o suéltalos en la página, y lee el resultado. Tiene que dar el asunto por bueno y decir que tus justificantes coinciden.
4. Si dice que algo no cuadra, guarda los ficheros y avisa a los otros dos cargos.

## 11. La hoja de lo que pasó (cada cargo)

Cada uno rellena su hoja mientras lo hace. **Sin datos personales**: ni nombres, ni seudónimos, ni capturas con ellos, ni la dirección de la instancia.

| Paso | Sin ayuda / con ayuda / no lo hice | Tiempo | Dónde dudé o me equivoqué | Lo que me sobró o me faltó |
|---|---|---|---|---|
| 1. Antes de empezar | | | | |
| 2. La passkey | | | | |
| 3. El borrador (quien opera) | | | | |
| 4. La constitución | | | | |
| 5. Abrir y la propuesta | | | | |
| 7. La deliberación | | | | |
| 8. El voto | | | | |
| 9. El acta (Secretaría-Tesorería y Presidencia) | | | | |
| 10. La comprobación | | | | |

Y al final, tres preguntas:

1. ¿Qué dice, con tus palabras, el resultado de la verificación?
2. ¿Qué harías si dijera que algo no cuadra?
3. ¿Esta guía te ha servido? ¿Qué no has entendido?

Las hojas se juntan y se revisan con quien desarrolla la plataforma. Lo que salga va a las issues de [`votaciones`](https://github.com/asociacionmycelium/votaciones/issues), sin datos personales.

## 12. Si algo no cuadra

- Si la frase de «Revisa antes de firmar» no dice lo que esperas, **no firmes**.
- Si la página no te deja hacer algo, dice por qué. Si no lo entiendes, manda el mensaje a quien opera la instancia, sin capturas con seudónimos.
- Si «Desde tu última visita» enseña una passkey que no reconoces, avisa a la Secretaría-Tesorería, que da fe de las passkeys.
- Si pierdes la passkey, mira [qué hacer](https://github.com/asociacionmycelium/votaciones/blob/main/docs/guia-de-miembros.md#añadir-o-sustituir-tu-passkey). El alta de la nueva la firma la Secretaría-Tesorería.
- Nadie arregla nada a mano en la instancia: cualquier cambio lo detecta la verificación.

## Después

La Presidencia apunta el resultado de P-003 en [`pendientes.md`](pendientes.md), con la referencia del acta (su SHA-256 en el libro de actas).
