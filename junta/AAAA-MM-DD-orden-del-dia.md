# Orden del día — Junta Directiva, primer procedimiento escrito (AAAA-MM-DD)

> Borrador. La Junta trata estos asuntos por escrito y sin sesión (art. 27.3), en la plataforma de [votaciones](https://github.com/asociacionmycelium/votaciones) de la Asociación, repartidos en lotes. Las reglas están en [`votaciones/junta-directiva.yaml`](../votaciones/junta-directiva.yaml). La fecha del nombre es la de apertura del primer asunto del lote 0.

## Cómo va

- **Un asunto, un registro.** Cada asunto se abre en la plataforma por separado. Tiene al menos 48 horas de deliberación y 48 de votación, su propia oposición y su propia acta. Los asuntos de un mismo lote se pueden abrir a la vez.
- **Tipo.** Un asunto `dar_cuenta` informa a la Junta y no se vota. Un asunto `acuerdo` se vota: a favor, en contra o abstención (art. 21.2). Si un P-NNN pide las dos cosas, sale en dos asuntos.
- **Oposición.** Cualquier miembro puede oponerse al procedimiento escrito hasta que se cierra la votación. Con una sola oposición, ese asunto pasa a sesión (art. 27.1). Los demás asuntos siguen.
- **Propuesta.** El texto de cada bloque de código es la propuesta literal, en texto plano, tal como se pega en la plataforma. Se puede corregir durante la deliberación, y se vota la última versión. La explicación completa está en su asunto de [`pendientes.md`](pendientes.md).
- **Lo que se publica** de cada asunto lo decide P-006. Hasta la inscripción, solo cargos, nunca nombres.

## Los lotes

Los 19 asuntos no se abren a la vez: cada lote se abre cuando la Junta ha acabado con el anterior. Los asuntos conservan su número, que no es el orden de apertura.

| Lote | Asuntos | Antes de abrirlo |
|---|---|---|
| 0 | 1 (P-014) | Lo de «Antes de abrir el primer asunto» |
| 1 | 2 (P-004), 7 (P-001), 8 (P-002) y 10 (P-006) | El acta de P-014, visada |
| 2 | 6, 13, 14 y 15 (P-012) | Texto al día y revisión legal |
| 3 | 16 (P-009), 17 (P-013), 18 (P-015) y 19 (P-016) | No antes del 18/01/2027, cuando entra en vigor la reforma que explica P-013 |
| 4 | 3 y 9 (P-005), 4 y 11 (P-010), 5 y 12 (P-011) | Texto al día y revisión legal; que cada cargo haya podido leer las decisiones D1 a D50 |

Están puestos al día los textos de los lotes 0, 1 y 3 (30/12/2026). Los de los lotes 2 y 4 se revisan antes de abrir cada uno.

## Antes de abrir el primer asunto (fuera de la plataforma)

1. Cada cargo recibe y conoce las notas «Para conocer» de P-014: quién ve el tráfico y la base de datos de la instancia, las reglas de la Junta en la plataforma y la conservación provisional.
2. **P-003, las licencias, ya está hecho:** fue el primer asunto real en la plataforma, con los tres cargos, por escrito y sin sesión, y su acta está visada desde el 29/12/2026. Sustituyó al acuerdo ficticio.
3. La constitución de la Junta en la plataforma y las passkeys de cada miembro se hicieron con P-003: no se repiten.

## Primera parte: la herramienta

### 1. Herramienta de votación y libro de actas electrónicos (P-014)

Tipo: `acuerdo` (arts. 22.1 y 27)

```text
La Junta Directiva acuerda deliberar y votar sus asuntos en la plataforma de votaciones de la Asociación, con las reglas del fichero votaciones/junta-directiva.yaml del repositorio documentos vigentes al abrir cada asunto, y llevar el libro de actas (art. 44.1) en soporte electrónico, empezando por el acta del asunto P-003, con firma electrónica (art. 27.4) y un sello de tiempo. En una cadena de bloques pública no se guarda ningún dato personal legible, ni cifrado, ni su hash directo: solo un compromiso con un valor secreto que se guarda fuera de ella. El acta y el voto firmado de cada cargo se conservan mientras hagan falta para probar los acuerdos y responder de ellos; la Junta fija su plazo antes del 31/12/2027 y, después, lo revisa cada año. Cualquier miembro puede pedir que un asunto se trate en sesión oponiéndose al procedimiento escrito.
```

Va solo, en el lote 0. Los Estatutos ya permiten el voto electrónico y el acuerdo sin sesión (arts. 27.2 y 27.3): lo que se acuerda aquí es la herramienta concreta y el libro de actas. El libro empieza con el acta de P-003, que se adoptó antes que este acuerdo; la Secretaría-Tesorería guarda una copia descargada (art. 25), y si este asunto no se adopta, esa acta se pasa al libro que se elija. Si alguien se opone, el asunto pasa a sesión, y los demás lotes esperan a que se resuelva.

## Segunda parte: los demás asuntos

### Para dar cuenta

#### 2. Publicación del manifiesto y de los Estatutos (P-004)

Tipo: `dar_cuenta`

```text
La Presidencia da cuenta de que el manifiesto y los Estatutos están publicados desde el 24/11/2026 en el repositorio público documentos de la Asociación, con licencia CC BY-SA 4.0. Del manifiesto se quitó la frase "Borrador para compartir entre las personas fundadoras". De los Estatutos se publica el texto íntegro aprobado en el acta fundacional, sin el cuadro de firmas, porque tiene datos personales de las personas promotoras. El texto publicado incluye el domicilio social (art. 7).
```

#### 3. Registro de decisiones de la plataforma de transparencia (P-005)

Tipo: `dar_cuenta`

```text
La Presidencia da cuenta del registro de decisiones de diseño de la plataforma de transparencia, de D1 a D50, en el fichero docs/01-vision-y-decisiones.md del repositorio transparencia, en el commit <commit al abrir>, y de las notas "Para conocer" del asunto P-005 de junta/pendientes.md del repositorio documentos.
```

#### 4. Asistentes de IA por cargo y acceso de IA a Odoo (P-010)

Tipo: `dar_cuenta`

```text
La Presidencia da cuenta del uso de asistentes de IA por cargo de la Junta Directiva: un repositorio privado por cargo, el primero el de la Presidencia, con sus procedimientos, su calendario y su registro, para que el cargo no dependa de la memoria de una persona. Sus reglas: ningún dato personal en los repositorios ni en los asistentes hasta revisar el proveedor de IA; cada persona usa su propia cuenta; el asistente prepara y la persona del cargo decide y firma. Da cuenta también de que desde el 30/11/2026, por decisión de la Presidencia, el acceso de IA a Odoo no deniega los campos personales, y de que en Odoo solo hay datos de prueba y, en su caso, de la Presidencia.
```

#### 5. Odoo como sistema contable y de gestión (P-011)

Tipo: `dar_cuenta`

```text
La Presidencia da cuenta de que la Asociación usará Odoo Community 19.0 con módulos OCA, autoalojado, como sistema contable cuando haya cuenta bancaria y, desde el 30/11/2026, como herramienta de gestión: tareas, proyectos, contactos, encuestas y eventos. El acceso de IA se hace por un servidor MCP autoalojado, con un usuario propio. Desde el 30/11/2026, por decisión de la Presidencia, ese usuario administra las aplicaciones (Proyecto, Eventos, Encuestas, Empleados, Partes de horas y Contabilidad) y puede validar cuentas bancarias, sin acceso a los ajustes generales. Cada escritura pasa por una vista previa y la confirma la persona que usa el asistente. La contabilidad aún no está instalada. El detalle está en el doc 02 del repositorio transparencia.
```

#### 6. Página de la Asociación y su publicación provisional (P-012)

Tipo: `dar_cuenta`

```text
La Presidencia da cuenta de la página de la Asociación, que es también la plataforma de transparencia, publicada de forma provisional en asociacionmycelium.org desde el 01/12/2026 para que la Junta la vea: el manifiesto, el estado de la Asociación, los asuntos de la Junta agrupados por estado, las secciones que aún no tienen datos y qué les falta, y el correo de contacto administracion@asociacionmycelium.org. Hoy no aparece en los buscadores. Da cuenta también de su texto de privacidad (privacidad.md del repositorio documentos), de las dos cookies de seguridad que pone Cloudflare por la protección contra bots, que desde el 10/12/2026 salen sobre todo cuando Cloudflare enseña una comprobación, de que Cloudflare trata los datos de las visitas como encargado de la Asociación para el registro que la Asociación ve en su panel y, por su cuenta, como responsable para proteger su red, incluida la detección de bots, y de que un cambio firmado en el repositorio documentos llega a la página sin sacar una versión nueva. Da cuenta, por último, de que la página tendrá una sección "Proyectos" con una ficha por cada proyecto público de la Asociación (decisión D48): nombre, descripción, estado, hitos, repositorio y avance técnico, sin tareas ni personas. La ficha sale del sistema contable en un fichero firmado del repositorio documentos. En la primera versión salen transparencia, votaciones y odoo.
```

### Para acuerdo

#### 7. Organización de la Asociación en GitHub (P-001)

Tipo: `acuerdo` (art. 22.7)

```text
La Junta Directiva ratifica la creación de la organización asociacionmycelium en GitHub y la aceptación de sus condiciones de servicio en nombre de la Asociación, con la configuración de seguridad descrita en el asunto P-001: autenticación en dos pasos obligatoria para sus miembros; en los repositorios públicos, commits firmados y cambios en la rama principal solo por pull request; revisión automática antes de publicar; solo acciones de GitHub; y, como paquetes públicos, solo las imágenes del software que la Asociación publica o usa, el contenido de su página y las copias de las imágenes base con las que se construyen.
```

Para conocer: en los repositorios públicos, la Presidencia puede unir un cambio sin la aprobación de otra persona. En los privados, el plan gratuito de GitHub no permite proteger la rama principal.

#### 8. Segunda persona owner de la organización en GitHub (P-002)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva ratifica que la persona que ocupa la Vicepresidencia sea la segunda owner de la organización asociacionmycelium en GitHub, con membresía privada, para que la organización no dependa de una sola cuenta. La Presidencia le dio ese rol el 14/12/2026.
```

La Vicepresidencia sustituye a la Presidencia (arts. 20 y 24), y la otra persona owner es la que gestiona el acceso a GitHub si cambia la Presidencia.

#### 9. Ratificación de las decisiones D1 a D50 (P-005)

Tipo: `acuerdo`

```text
La Junta Directiva ratifica las decisiones D1 a D50 del registro de decisiones de diseño de la plataforma de transparencia, tal como están en el fichero docs/01-vision-y-decisiones.md del repositorio transparencia, en el commit <commit al abrir>.
```

Si en la deliberación algún miembro quiere dejar fuera alguna decisión, la propuesta se corrige antes de votar, y esa decisión va en un asunto aparte.

#### 10. Qué se publica de cada asunto de la Junta (P-006)

Tipo: `acuerdo`

```text
La Junta Directiva acuerda publicar, en el repositorio documentos y en la página de la Asociación, de cada asunto que trate: su título, su tipo, el texto de la propuesta, el resultado (adoptado, no adoptado o dado cuenta) y la fecha, en los siete días naturales siguientes al cierre, y el SHA-256 de su acta cuando esté visada. Cualquier miembro de la Junta puede pedir, antes de que venza ese plazo, que se amplíe hasta treinta días naturales. Si el título o la propuesta tienen datos personales, se publican sin ellos; si aun así se puede saber de quién se trata, el asunto no se publica. No se publica el acta, ni el voto de cada cargo, ni quién se opuso al procedimiento escrito, ni quién se apartó por conflicto de intereses, ni un recuento que deje deducir el voto, mientras no haya un análisis propio de su base jurídica. Hasta la inscripción en el Registro Nacional de Asociaciones solo aparecen cargos, nunca nombres.
```

Los plazos de siete y treinta días son una propuesta: se pueden cambiar en la deliberación. La excepción de los datos personales es para asuntos como la admisión de una persona socia o un expediente disciplinario (arts. 22.4 y 22.5).

#### 11. Datos básicos de la Junta en los asistentes de IA (P-010)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva acuerda que los asistentes de IA de la Junta puedan leer en Odoo el nombre, el domicilio, el correo y, como mucho, el DNI de cada persona de la Junta que lo consienta, solo para preparar las convocatorias, las comunicaciones y los trámites de la Junta. Cada persona da o niega su consentimiento por separado, fuera de este acuerdo, con una declaración expresa, después de saber que puede retirarlo en cualquier momento tan fácilmente como lo dio. El consentimiento se guarda fuera de git, en un sistema con control de acceso.
```

El consentimiento de cada persona no se vota: se pide después, a cada una por separado.

#### 12. Acceso de IA a Odoo: administración de las aplicaciones (P-011)

Tipo: `acuerdo` (arts. 22.1, 25 y 44.1)

```text
La Junta Directiva acuerda mantener el acceso de IA a Odoo como administrador de las aplicaciones (Proyecto, Eventos, Encuestas, Empleados, Partes de horas y Contabilidad), sin acceso a los ajustes generales, con cada escritura confirmada tras una vista previa por la persona que usa el asistente. En Contabilidad, la IA hace el trabajo (registrar facturas y pagos, conciliar los extractos bancarios, validar las cuentas bancarias de pago, preparar las cuentas) y la Secretaría-Tesorería, que lleva la contabilidad (art. 25), lo revisa y da su conformidad antes de que quede firme o de que se use para pagar. La Secretaría-Tesorería puede encargar esa revisión a la Presidencia, que le da cuenta del resultado, siempre que no la haga quien confirmó esa escritura en Odoo. La Junta revisa esta regla cuando la contabilidad esté en marcha.
```

La idea: la IA quita el trabajo mecánico, con menos margen de error que a mano, y una persona certifica que está bien. Cómo se hace en Odoo esa conformidad (borradores que valida la Secretaría-Tesorería, una revisión de lo conciliado, o las dos) se concreta al instalar la contabilidad, que aún no está instalada. Si no se adopta, se abre otro asunto con la regla anterior: la IA solo deja borradores que contabiliza una persona.

#### 13. Contenido de la página y su publicación (P-012)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva aprueba el contenido actual de la página de la Asociación en asociacionmycelium.org, acuerda que se mantenga publicada y que pueda aparecer en los buscadores.
```

#### 14. Privacidad de la página y cookies de seguridad (P-012)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva aprueba el texto de privacidad de la página (privacidad.md del repositorio documentos, en el commit <commit al abrir>) y acuerda mantener la protección contra bots de Cloudflare con sus dos cookies de seguridad, sin banner de cookies, tal como explica ese texto.
```

En P-012 consta lo que no está verificado: si esas cookies quedan exentas del consentimiento y si la norma de cookies alcanza a una web sin actividad económica.

#### 15. Información general en el pie de la página (P-012)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva acuerda que el pie de la página de la Asociación lleve una información general voluntaria con la denominación, el NIF y el correo administracion@asociacionmycelium.org, sin domicilio.
```

#### 16. Consentimiento de las personas socias para publicar su condición (P-009)

Tipo: `acuerdo`

```text
La Junta Directiva acuerda pedir a cada persona socia, en el alta o después si ya lo es, su consentimiento para publicar su condición de socia, de forma expresa, separada de lo demás y después de informarla. Darlo es voluntario: negarse o retirarlo no afecta a su condición de socia. Puede retirarlo en cualquier momento, con la misma facilidad con la que lo dio, y entonces se quita de la página sin dilación. Solo se publica de quien lo haya dado, y solo el nombre con el que quiera aparecer. No se publica nada hasta la inscripción en el Registro Nacional de Asociaciones. Los datos de socios nunca se guardan en git.
```

Qué se publica («el nombre con el que quiera aparecer»: un alias, el nombre de pila o el nombre completo) lo decide cada persona, para exponer solo lo que quiera. Se puede cambiar en la deliberación.

Para conocer: antes de pedir el consentimiento se da la información de protección de datos (art. 13 del RGPD), y la Asociación tiene que poder demostrar que lo tiene (art. 7.1); esa prueba se guarda fuera de git. Cualquiera puede copiar lo que se publica en la página: al retirar el consentimiento se quita de ella y se toman medidas razonables para avisar a quien lo enlace o lo copie (art. 17.2), pero no se puede prometer que desaparezca de todo internet. Cotejado el 30/12/2026.

#### 17. Registro de actividades de tratamiento (P-013)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva acuerda llevar un registro sencillo de las actividades de tratamiento de datos personales: una tabla con cada tratamiento (los datos técnicos de las visitas a la página, la relación de socios, el voto de cada cargo en la plataforma de votaciones y los demás que haya), para qué se hace, qué tipos de datos usa, quién los recibe y cuánto se conservan. La tabla no contiene datos de ninguna persona. La mantiene al día la Presidencia, que puede prepararla con el asistente de IA, y se revisa al menos una vez al año.
```

La Presidencia lo propone porque hoy lleva la parte técnica: la página, Odoo y la plataforma de votaciones. Para conocer: desde el 18/01/2027 la obligación de llevar este registro no alcanza a las organizaciones que emplean a menos de 1 000 personas, salvo en los tratamientos con probable alto riesgo (Reglamento (UE) 2026/2835, arts. 1 y 8, que cambia el art. 30.5 del RGPD; cotejado el 30/12/2026). Lo probable es que la Asociación quede exenta; es interpretación, sin criterio oficial encontrado. Se propone llevarlo aunque no sea obligatorio, porque la Asociación sigue teniendo que demostrar que cumple (art. 5.2 del RGPD) y ayuda a fijar cuánto se conserva cada dato. El plazo del acta y del voto firmado lo fija la Junta según P-014, y no depende de este asunto.

#### 18. Proyecto de software de votaciones (P-015)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva acuerda que la plataforma de votaciones sea un proyecto de software de la Asociación, con licencia AGPL-3.0-or-later (art. 6.1), y proponer a la Asamblea General un reglamento de régimen interno que permita licencias duales (arts. 6.4 y 15.7). Hasta que la Asamblea lo apruebe, haya una política de contribuciones (P-007) y los derechos necesarios se hayan cedido por escrito a la Asociación, solo rige la AGPL y no se aceptan contribuciones externas.
```

Para conocer: la propuesta no dice que la Asociación sea titular de los derechos. Sin una cesión por escrito, los derechos sobre lo que escriben las personas voluntarias son suyos (arts. 5.1 y 45 de la Ley de Propiedad Intelectual, cotejados el 30/12/2026). La explicación completa está en P-015.

#### 19. Proyecto de software lazareto (P-016)

Tipo: `acuerdo` (art. 22.1)

```text
La Junta Directiva acuerda que lazareto, una pasarela de correo en cuarentena para personas y agentes de IA, sea un proyecto de software de la Asociación. Se publicará con licencia AGPL-3.0-or-later (art. 6.1) cuando se valide su piloto y se compruebe que el repositorio no expone datos personales ni credenciales. Hasta entonces, el repositorio es privado. Hasta que haya una política de contribuciones (P-007), no se aceptan contribuciones externas.
```

Para conocer: está en desarrollo; tiene código, pero todavía no se usa con un buzón real. El art. 6.1 de los Estatutos dice que el software se publicará con licencia libre, y no dice cuándo: con este acuerdo, la Junta fija el momento. Publicar el repositorio antes de validar el piloto prometería algo no probado. La propuesta no dice quién es titular de los derechos, por lo que se explica en P-015.

## Fuera de este procedimiento

- **P-003**, las licencias: adoptado, con el acta visada el 29/12/2026 (ver [`pendientes.md`](pendientes.md)).
- **P-017**, las cuentas de 2026: se tratan solas en la plataforma, después de P-003; si el 01/03/2027 no se han abierto, en sesión (arts. 27.1 y 44.2).
- **P-007**, la política de contribuciones: hasta la primera contribución externa.
- **P-008**, la composición de la Junta en la página: después de la inscripción.
- **Los consentimientos del asunto 11:** cada persona por separado, después del acuerdo.
