# Primer asunto (P-003): guía de quien opera la instancia

[← Página común](../primer-asunto-en-la-plataforma.md) · Guías de los cargos: [Presidencia](presidencia.md) · [Vicepresidencia](vicepresidencia.md) · [Secretaría-Tesorería](secretaria-tesoreria.md)

Quien opera la instancia prepara dos cosas: el borrador de la constitución de la Junta y el texto de la propuesta. No vota ni firma en el órgano. Entra con **su passkey de operar**, que está en la configuración de la instancia.

**Si además eres uno de los cargos,** tienes dos passkeys en el mismo dispositivo: la de operar y la de miembro, con tu seudónimo. Usa la de operar solo en los pasos de esta guía. Para todo lo demás, sigue la guía de tu cargo con la de miembro. **La passkey de operar nunca entra en la constitución.**

La dirección de la instancia: **https://votaciones.asociacionmycelium.org/firmar?organo=junta_directiva**

Las capturas son de una prueba con seudónimos inventados (Abeto, Brezo y Cedro). Lo que hay que pulsar va marcado en rojo.

---

## Antes del día 0

- [ ] **Comprueba que entras con tu passkey de operar.** Abre la dirección en el dispositivo en el que la tienes. En «Con qué passkey», elígela y pulsa «Entrar con mi passkey».

  ![Elegir la passkey y entrar](img/opera-01-entrar.webp)

  **Ha ido bien si** la página dice «Has entrado como quien opera la instancia» y, en «Lo que te toca», que preparas el borrador de la constitución:

  ![Dentro, como quien opera](img/opera-02-dentro.webp)

  Si no te sale tu passkey en la lista, elige «Otra passkey de este dispositivo». Si no puedes entrar, para: sin ella no hay constitución.
- [ ] **Manda la dirección a los tres cargos** por correo, con el enlace a la guía de su cargo. Pídeles que comprueben que la página les carga.

## Día 0: el borrador de la constitución

Cada cargo crea su passkey y te manda un enlace que empieza por `https://votaciones.asociacionmycelium.org/firmar?organo=junta_directiva#envio=…`.

- [ ] **Entra con la passkey de operar** (como antes).
- [ ] **Abre el primer enlace en esa misma pestaña.** Pégalo en la barra de direcciones o púlsalo. La página lo pone en la primera fila de «Preparar el borrador», dentro de «Constituir el órgano»:

  ![El primer enlace, en su fila](img/opera-03-primer-enlace.webp)

- [ ] **Pega los otros dos enlaces**, cada uno en el recuadro «El enlace que ha mandado el miembro…» de su fila. El seudónimo se rellena solo.
- [ ] **En cada fila, elige el cargo** (`presidencia`, `vicepresidencia`, `secretaria_tesoreria`) y deja marcado «Vota».
- [ ] **Quita la cuarta fila.** El formulario propone una por cada cargo de las reglas, y la vocalía no está ocupada. Pulsa su «Quitar» (si la dejas vacía, la página no la cuenta):

  ![Quitar la fila que sobra](img/opera-04-quitar-fila.webp)

- [ ] **Comprueba con cada cargo, por teléfono o en persona, que el seudónimo de su fila es el suyo.** Después, la composición solo cambia con un acto firmado.
- [ ] **Pulsa «Preparar la constitución».** Así tiene que quedar:

  ![El borrador, con las tres filas](img/opera-05-borrador.webp)

- [ ] **Revisa y sube el borrador.** La página enseña en una frase lo que sube: los tres seudónimos, con su cargo y su voto. Si cuadra, pulsa «Subir el borrador»:

  ![Revisar el borrador](img/opera-06-revisa-borrador.webp)

  **Ha ido bien si** sale «Borrador subido»:

  ![Borrador subido](img/opera-07-borrador-subido.webp)

- [ ] **Avisa a los tres cargos** de que ya pueden firmar la constitución.

## Día 1: la propuesta, en cuanto la Presidencia abra el asunto

La Presidencia abre el asunto `P-003` con su passkey de miembro. **Justo después,** envías el texto de la propuesta. **Sin propuesta, la votación no se abre nunca:** al acabar la deliberación, el asunto se queda parado.

- [ ] **Entra con la passkey de operar en el asunto:** https://votaciones.asociacionmycelium.org/firmar?organo=junta_directiva&asunto=P-003 (si estabas dentro con otra passkey, pulsa antes «Salir»).
- [ ] **En «Enviar la propuesta», pega el texto literal** de la [página común](../primer-asunto-en-la-plataforma.md#la-propuesta). Cópialo; no lo escribas a mano. Pulsa «Enviar la propuesta»:

  ![Enviar la propuesta](img/opera-08-propuesta.webp)

  **Ha ido bien si** arriba sale «Propuesta registrada.»:

  ![Propuesta registrada](img/opera-09-propuesta-registrada.webp)

  Después, en «La propuesta» del asunto, tiene que salir el mismo texto. Es el que leen los cargos.

- [ ] **Si durante la deliberación cambia el texto,** envía la versión nueva igual, **antes de que acabe la deliberación**. Se vota la última versión.

## Durante el asunto

- [ ] **No instales ninguna versión nueva de la plataforma** hasta que el acta esté visada.
- [ ] **Al final, manda a los cargos la página de verificación** (`verificar.html`) con su SHA-256. Descárgala de la [última versión publicada](https://github.com/asociacionmycelium/votaciones/releases/latest), no uses una anterior. Es para el paso «Comprobar el asunto» de su guía.

## Si algo no cuadra

- Si la página rechaza algo, el mensaje dice por qué. Apúntalo en tu hoja y no lo repitas a ciegas.
- No cambies nada a mano en la instancia: la verificación lo detecta.
- Lo demás, en la [página común](../primer-asunto-en-la-plataforma.md#si-algo-no-cuadra).
