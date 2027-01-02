# Reglas de la asociación en la plataforma de votaciones

La plataforma de votaciones ([`votaciones`](https://github.com/asociacionmycelium/votaciones)) es genérica: las reglas de cada órgano son configuración de la instancia de cada organización. Aquí están las de la asociación, sacadas de los [Estatutos](../estatutos.md). Siguen el [modelo de reglas](https://github.com/asociacionmycelium/votaciones/blob/main/docs/modelo-de-reglas/README.md), versión 1 del esquema.

| Fichero | Órgano | Artículos |
|---|---|---|
| [`junta-directiva.yaml`](junta-directiva.yaml) | Junta Directiva | 16, 21, 23, 25, 27 y 28 |
| [`asamblea-general.yaml`](asamblea-general.yaml) | Asamblea General | 10 a 14, 25, 27 y 28 |

La prueba de P-014 es con la Junta. La Asamblea está porque la Junta le eleva un asunto en dos casos: un empate que se repite (art. 21.3) y un conflicto de intereses que afecta a todos sus miembros (art. 28.3). La plataforma no admite que un órgano eleve a otro que no está en la instancia.

El primer asunto de la Junta en la plataforma, paso a paso para cada cargo, está en [`junta/primer-asunto-en-la-plataforma.md`](../junta/primer-asunto-en-la-plataforma.md).

Si cambian los Estatutos, se cambian estas reglas en el mismo commit o en el siguiente. Un asunto se rige por las reglas vigentes cuando se abre, y su apertura cita el SHA-256 del fichero.

**Desde la versión 0.7.0 de la plataforma ([D48](https://github.com/asociacionmycelium/votaciones/blob/main/docs/decisiones.md), [votaciones#38](https://github.com/asociacionmycelium/votaciones/issues/38)), estas reglas se pueden cambiar aunque el órgano tenga asuntos abiertos.** Cada asunto abierto sigue hasta el acta con las reglas que citó al abrirse, y las nuevas valen para los asuntos que se abran después. Al arrancar, la instancia avisa en su registro de cada asunto que sigue con otras reglas. **Una excepción:** el cargo que da fe de las passkeys (`credenciales.da_fe`) no basta con cambiarlo en estas reglas. Desde la versión 0.9.0, el cambio se registra también en el órgano, firmado por quien tiene el cargo hasta entonces ([D51](https://github.com/asociacionmycelium/votaciones/blob/main/docs/decisiones.md), [votaciones#42](https://github.com/asociacionmycelium/votaciones/issues/42)). Primero se ponen las reglas nuevas en la instancia; hasta que se registra el cambio, la instancia avisa y no abre asuntos en el órgano. Quien da fe hasta entonces lo prepara y lo firma en «Cambiar la composición del órgano» de la página que firma. Desde la versión 0.8.0, la página que firma también usa dentro de un asunto abierto las reglas que citó al abrirse ([votaciones#41](https://github.com/asociacionmycelium/votaciones/issues/41)).

**La Asamblea necesita la versión 0.17.0 de la plataforma o una posterior.** Sus reglas dejan delegar el voto (art. 13.2), y desde esa versión quien representa a otro socio firma un voto por cada uno que delegó en él ([D71](https://github.com/asociacionmycelium/votaciones/blob/main/docs/decisiones.md), [votaciones#135](https://github.com/asociacionmycelium/votaciones/issues/135)). Con una versión anterior, no se constituye la Asamblea en la instancia.

## Interpretaciones

Los Estatutos no lo dicen todo, y el modelo de reglas no admite valores por defecto. Lo que sigue es interpretación. La Junta lo conoce en P-014 y puede cambiarlo.

**Junta Directiva:**
- **Plazos mínimos del acuerdo por escrito** (art. 27.3): 48 horas de deliberación y 48 horas de votación, igual que la antelación de la convocatoria (art. 21.1). Los Estatutos no fijan plazos.
- **La oposición al procedimiento escrito** (art. 27.3, «si ningún miembro se opone»): puede oponerse cualquier miembro, también quien se aparta por conflicto, hasta que se cierra la votación. Con una oposición, el asunto pasa a sesión.
- **«Mayoría de votos»** (art. 21.2): más votos a favor que en contra, como define la mayoría simple el art. 14.1. Las abstenciones no cuentan.
- **Quién asiste en el acuerdo por escrito** (art. 21.2): quien vota, también si se abstiene.
- **Sin quórum:** si en el acuerdo por escrito no votan bastantes miembros antes del cierre, el acta dice «sin quórum, no hay acuerdo» y el asunto termina. Para volver a intentarlo se abre otro, por escrito o en sesión. Los Estatutos no prevén ni una prórroga ni una segunda convocatoria para la Junta.
- **Quién da fe de las passkeys** de cada miembro (las altas y las bajas): la Secretaría-Tesorería, que custodia la documentación y los libros (art. 25).
- **El acta** recoge todo lo que la plataforma sabe poner, también el voto de cada cargo y que nadie se opuso al procedimiento escrito. Es lo que recomienda el [análisis](../analisis/votacion-electronica-y-actas.md), apartado 5.
- **Quién firma el acta:** la levanta la Secretaría-Tesorería (art. 25) y la visa la Presidencia (art. 23). Desde la versión 0.8.0 de la plataforma ([votaciones#39](https://github.com/asociacionmycelium/votaciones/issues/39)), la instancia solo acepta la firma de quien tiene ese cargo en el censo del asunto, y la verificación da cualquier otra como fallo.

**Asamblea General:**
- **El empate:** los Estatutos no lo regulan. Con «más votos a favor que en contra» (art. 14.1), un empate no llega a la mayoría, y la propuesta se rechaza.
- **Si todos están afectados por un conflicto:** el art. 28.3 solo lo dice de la Junta. Aquí la propuesta se rechaza.
- **La reunión sin convocatoria:** los Estatutos no la prevén para la Asamblea.
- **El voto** es nominal: la plataforma todavía no hace voto secreto. El acta no recoge el voto de cada socio.
- **Quién firma el acta:** los mismos cargos de la Junta, porque quienes tienen la Presidencia y la Secretaría-Tesorería actúan como presidente y secretario de la Asamblea (art. 13.3).

**Lo que las reglas no recogen:**
- La sustitución de la Presidencia (art. 20): el cargo lo tiene quien figura en la composición del órgano en la plataforma. Un cambio de composición no cambia el censo de los asuntos ya abiertos. Desde la versión 0.9.0 ([D50](https://github.com/asociacionmycelium/votaciones/blob/main/docs/decisiones.md), [votaciones#43](https://github.com/asociacionmycelium/votaciones/issues/43)), si quien tenía la Presidencia al abrir un asunto no puede visar su acta, quien da fe registra la sustitución con un cambio de composición, y quien sustituye visa el acta citando esa posición del registro del órgano. Tiene que estar en el censo del asunto: quien entró en el órgano después de abrirse no lo firma.
- Quién es miembro y qué cargo ocupa. Son datos de la instancia, no de estas reglas, y nunca van en git.

## Comprobarlas

Con el programa del servidor de la plataforma, sin arrancarlo:

```bash
votaciones-servidor --comprobar instancia.yaml
```

La configuración de la instancia cita los dos ficheros en `organos` (`junta_directiva` y `asamblea_general`). La orden escribe el SHA-256 de cada fichero, que tiene que coincidir con `sha256sum` de estos ficheros.
