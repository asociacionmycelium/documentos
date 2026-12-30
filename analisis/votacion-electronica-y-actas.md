# Votación electrónica, acuerdos sin sesión y libro de actas: marco legal

> **Qué es este documento.** El análisis legal que acompaña al asunto P-014 de la Junta Directiva. Explica qué dicen las normas en vigor sobre cómo la Junta puede reunirse, votar y dejar constancia de sus acuerdos por medios electrónicos. **No es asesoramiento jurídico.**
>
> **Cómo leerlo.** Cotejado el 02/12/2026 y de nuevo el 20/12/2026 en fuente primaria: legislación consolidada del BOE (API de datos abiertos), EUR-Lex/Cellar y el texto oficial del Comité Europeo de Protección de Datos (EDPB). Cada apartado separa:
> - **Verificado:** cita literal, con la norma y la fecha de su versión consolidada.
> - **Interpretación:** lectura propia que no respalda ninguna fuente oficial.
> - **NO VERIFICADO:** lo que no se ha podido cotejar.
>
> Los artículos de los Estatutos se citan después de comprobarlos en [`estatutos.md`](../estatutos.md).
>
> Las páginas del Ministerio del Interior se leyeron el 02/12/2026. El 20/12/2026 no se pudieron abrir, así que lo que dicen no está comprobado de nuevo.

## Resumen

1. **Ninguna ley impide que la Junta se reúna en línea, vote por medios electrónicos o tome acuerdos por escrito y sin sesión.** La LO 1/2002 deja el funcionamiento de los órganos a los Estatutos. Los arts. 27.1, 27.2 y 27.3 de los Estatutos lo prevén. Las normas de la etapa COVID que lo permitían a todas las asociaciones solo se aplicaron en 2020 y en 2021.
2. **Las actas de la Junta no se presentan en ningún sitio: se guardan.** La asociación lleva un libro de actas (Estatutos, art. 44.1). Al Registro Nacional solo van los actos de una lista cerrada. Los que nos afectarán son los cambios de los titulares de la Junta y las modificaciones de los Estatutos.
3. **La firma del libro de actas la deciden los Estatutos.** Ninguna norma exige firma cualificada para las actas. **Lo que se presenta al Registro se presenta por vía electrónica.** La firma que la Administración tiene que aceptar siempre es la cualificada, o la avanzada con certificado cualificado.
4. **Un sello de tiempo no cualificado vale como prueba, pero sin presunción.** Esto incluye OpenTimestamps sobre Bitcoin. Si alguien lo impugna, la asociación tendrá que proponer prueba de la fecha y la integridad, y el tribunal la valorará. Solo el sello cualificado se presume exacto.
5. **En una cadena de bloques pública no se ancla nunca el hash en bruto de un documento con datos personales.** Para el EDPB, ese hash sigue siendo dato personal. En una Junta pequeña, nombrar el cargo («la Secretaría-Tesorería») ya identifica a una persona. Lo que se ancla es un compromiso con un valor secreto guardado fuera de la cadena.
6. **Para registrar el voto nominal de cada cargo no hay una base jurídica fijada.** Ni una norma ni la autoridad de control la fijan para las asociaciones. La propuesta, que es interpretación, es esta: la obligación legal del libro de actas para el acta, y el interés legítimo para el sentido del voto de cada cargo.

## 1. Ley aplicable

**Verificado.** La Ley Orgánica 1/2002, de 22 de marzo, reguladora del Derecho de Asociación, está vigente. Su texto consolidado es [BOE-A-2002-5852](https://www.boe.es/buscar/act.php?id=BOE-A-2002-5852), actualizado el 18/12/2025; la última modificación es la LO 3/2025, en vigor desde el 29/06/2025.

- Art. 25.1.a: el Registro Nacional inscribe las asociaciones «de ámbito estatal y todas aquéllas que no desarrollen principalmente sus funciones en el ámbito territorial de una Comunidad Autónoma».
- Disposición final primera, apartado 5: «Los restantes preceptos de la Ley serán de aplicación a las asociaciones de ámbito estatal».

La Ley 4/2006, de 23 de junio, de Asociaciones de Andalucía, también está vigente ([BOE-A-2006-14195](https://www.boe.es/buscar/act.php?id=BOE-A-2006-14195), sin modificaciones). Su art. 1.2: «El ámbito de aplicación de esta Ley se extiende a las asociaciones que desarrollan sus actividades principalmente en Andalucía y no están reguladas en ninguna legislación específica, sin perjuicio de lo dispuesto en su disposición final primera».

**Interpretación.**
- Los Estatutos fijan como ámbito «todo el territorio del Estado» (art. 8). Por eso se parte de la LO 1/2002 (disposición final primera, apartado 5) y no de la ley andaluza.
- Las dos leyes atienden a dónde desarrolla principalmente sus actividades la asociación (LO 1/2002, art. 25.1.a; Ley 4/2006, art. 1.2). Eso no se ha verificado. Si en la práctica actuara casi solo en Andalucía, habría que revisarlo.
- Con lo cotejado, aunque se aplicara la ley andaluza no parece que cambiara lo esencial. Su art. 14.4 dice que el acta la firma la Secretaría con el visto bueno de la Presidencia, y eso ya está en los Estatutos (arts. 23 y 25). Su art. 11.2 remite el voto electrónico a «la forma que reglamentariamente se establezca», y no consta ese reglamento: el análisis del BOE no registra ningún desarrollo, y el único reglamento andaluz de asociaciones (Decreto 152/2002) es anterior a la ley y no regula el voto electrónico. No se han cotejado el BOJA ni la Ley andaluza 6/2025, del Tercer Sector de Acción Social (NO VERIFICADO).
- La inscripción en el Registro Nacional sigue en trámite.

## 2. Reuniones en línea, voto electrónico y acuerdos sin sesión

**Verificado (LO 1/2002, texto consolidado citado en el apartado 1).**
- Art. 7.1.h: los Estatutos deben regular «la forma de deliberar, adoptar y ejecutar sus acuerdos y las personas o cargos con facultad para certificarlos».
- Art. 11.2: «En cuanto a su régimen interno, las asociaciones habrán de ajustar su funcionamiento a lo establecido en sus propios Estatutos, siempre que no estén en contradicción con las normas de la presente Ley Orgánica y con las disposiciones reglamentarias que se dicten para la aplicación de la misma». La STC 133/2006, de 27 de abril ([BOE-T-2006-9174](https://www.boe.es/diario_boe/xml.php?id=BOE-T-2006-9174), leída el 30/12/2026), declara inconstitucional la disposición final primera, apartado 2, «en cuanto hace referencia al art. 7.1 i) y al art. 11.2, este último en el concreto inciso "y con las disposiciones reglamentarias que la desarrollen"». Pero no anula esos preceptos: su aplicación «se limitará a las asociaciones de competencia estatal». Interpretación: con el ámbito estatal de los Estatutos (art. 8), el art. 11.2 se aplica entero a esta asociación.
- Art. 2.5: «La organización interna y el funcionamiento de las asociaciones deben ser democráticos, con pleno respeto al pluralismo».
- Búsqueda en todo el texto vigente: no hay ninguna regla sobre reuniones telemáticas, voto electrónico ni acuerdos sin sesión. La ley ni lo exige ni lo prohíbe. Las reglas supletorias del art. 12 no regulan cómo se reúne ni cómo vota el órgano de representación: la letra a) fija sus facultades y las letras b) a d) tratan la Asamblea.

**Verificado: las normas COVID han caducado.**
- Real Decreto-ley 8/2020, art. 40 ([BOE-A-2020-3824](https://www.boe.es/buscar/act.php?id=BOE-A-2020-3824), consolidado actualizado el 06/02/2026; el art. 40 en su redacción del 31/03/2021): permitía, «aunque los estatutos no lo hubieran previsto», las sesiones por videoconferencia y los acuerdos «mediante votación por escrito y sin sesión», pero solo «hasta el 31 de diciembre de 2020».
- Real Decreto-ley 34/2020, art. 3 ([BOE-A-2020-14368](https://www.boe.es/buscar/act.php?id=BOE-A-2020-14368), consolidado actualizado el 25/02/2026): lo extendió a 2021. Para los órganos de administración de las asociaciones, el apartado 4, que añadió el Real Decreto-ley 2/2021 ([BOE-A-2021-1130](https://www.boe.es/buscar/act.php?id=BOE-A-2021-1130)) con efectos desde el 27/01/2021, dice: «Excepcionalmente durante el año 2021, aunque los estatutos no lo hubieran previsto, los acuerdos de los órganos de administración de las asociaciones […] podrán adoptarse mediante votación por escrito y sin sesión».

**Verificado (página del Ministerio del Interior, leída el 02/12/2026; la página no tiene fecha).** La página [Inscripciones en el Registro Nacional de Asociaciones](https://www.interior.gob.es/opencms/es/servicios-al-ciudadano/tramites-y-gestiones/asociaciones/inscripciones-registrales-de-las-asociaciones/), en el apartado «Modalidad de reunión de las juntas o asambleas», dice: «De acuerdo con el Real Decreto-ley 34/2020, de 17 de noviembre, las juntas o asambleas de asociados o de socios deberán reunirse de manera presencial, a no ser que se especifique en sus estatutos la posibilidad de realizar juntas o asambleas telemáticas».

**Consecuencia.** Los Estatutos lo especifican:
- reuniones presenciales, telemáticas o mixtas (art. 27.1);
- voto electrónico que garantice la identidad y la integridad (art. 27.2);
- acuerdos de la Junta por escrito y sin sesión, si ningún miembro se opone (art. 27.3);
- actas con firma electrónica y libros en soporte electrónico (art. 27.4).

Las garantías de identidad e integridad son una exigencia de los Estatutos, no de la ley. Cualquier herramienta de votación de la Junta tiene que poder demostrarlas.

## 3. Qué se presenta al Registro y qué se guarda

**Verificado.** El Reglamento del Registro Nacional de Asociaciones (Real Decreto 949/2015) está vigente. Su texto consolidado es [BOE-A-2015-11429](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11429), actualizado el 19/12/2025, y el art. 34 no tiene modificaciones. El art. 34.2 enumera las inscripciones que se hacen a solicitud de la asociación:
- constitución;
- constitución de federaciones, confederaciones y uniones;
- transformación;
- modificación de estatutos;
- identidad de los titulares de la junta directiva;
- apertura y cierre de delegaciones;
- incorporación y separación de federaciones o entidades internacionales;
- fusión;
- disolución;
- delegaciones de asociaciones extranjeras.

La página del Ministerio citada en el apartado 2 reproduce la misma lista.

**Verificado (LO 1/2002).**
- Art. 28.2.a: en el Registro se deposita «el acta fundacional y aquéllas en que consten acuerdos que modifiquen los extremos registrales o pretendan introducir nuevos datos en el Registro».
- Art. 14.1: las asociaciones han de «recoger en un libro las actas de las reuniones de sus órganos de gobierno y representación».
- Art. 14.2: «Los asociados podrán acceder a toda la documentación que se relaciona en el apartado anterior, a través de los órganos de representación, en los términos previstos en la Ley Orgánica 15/1999 […]». Esa ley la derogó la LO 3/2018 ([BOE-A-2018-16673](https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673), disposición derogatoria única, apartado 1), «sin perjuicio de lo previsto en la disposición adicional decimocuarta y en la disposición transitoria cuarta».
- Art. 14.3: «Las cuentas de la asociación se aprobarán anualmente por la Asamblea General».

**Verificado (RD 949/2015, art. 52.1).** Para inscribir a los titulares de la junta directiva hay que acompañar el acta o el acuerdo en el que conste su designación y su fecha, con: «a) Los datos de identidad y domicilio, si son personas físicas. […] c) Cargos que ostentan dentro del órgano de representación. d) La fecha de la elección o nombramiento de los titulares entrantes. e) La fecha de la revocación y el cese, en su caso, de los titulares salientes f) La firma de los titulares entrantes y, en su caso, de los salientes».

**Verificado (ficha del trámite [Inscripción de la identidad de los titulares de la junta directiva](https://www.interior.gob.es/opencms/es/servicios-al-ciudadano/tramites-y-gestiones/asociaciones/inscripciones-registrales-de-las-asociaciones/inscripcion-de-la-identidad-de-los-titulares-de-la-junta-directiva-u-organo-de-representacion/), leída el 02/12/2026; la página no tiene fecha).**
- Hay que presentar la solicitud «formulada por el representante de la entidad», con «lugar, fecha y firma del solicitante».
- Hay que presentar el acta, o un certificado del acta, con los datos de identidad de los titulares, su fecha de nombramiento y las firmas de los entrantes y, en su caso, de los salientes.
- «La inscripción de los titulares de la junta directiva está exenta del pago de la tasa».
- «A partir del 20 de octubre de 2021 las notificaciones relativas a este procedimiento se realizarán exclusivamente de forma electrónica en la Dirección Electrónica Habilitada Única».

**Consecuencia.**
- Las actas ordinarias de la Junta se guardan en el libro de actas (Estatutos, art. 44.1). No se presentan.
- Las personas socias pueden consultar el libro (Estatutos, art. 33.3; LO 1/2002, art. 14.2).
- Solo se presenta al Registro, como certificado, el acta de un acuerdo que cambie datos registrales: titulares de la Junta, Estatutos, domicilio y los demás de la lista. Ese certificado lleva datos personales completos, así que se genera y se guarda fuera de cualquier repositorio.

## 4. Firma de las actas y de lo que se presenta al Registro

**Verificado.** El Reglamento (UE) n.º 910/2014 (eIDAS) se ha cotejado en su versión consolidada a 18/10/2024 ([CELEX 02014R0910-20241018](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:02014R0910-20241018)), que incluye el Reglamento (UE) 2024/1183.
- Art. 3.10: «"firma electrónica", los datos en formato electrónico anejos a otros datos electrónicos o asociados de manera lógica con ellos que utiliza el firmante para firmar».
- Art. 26.1: la firma avanzada debe:
  - «a) estar vinculada al firmante de manera única;
  - b) permitir la identificación del firmante;
  - c) haber sido creada utilizando datos de creación de la firma electrónica que el firmante puede utilizar, con un alto nivel de confianza, bajo su control exclusivo, y
  - d) estar vinculada con los datos firmados por la misma de modo tal que cualquier modificación ulterior de los mismos sea detectable».
- Art. 25.1: «No se denegarán efectos jurídicos ni admisibilidad como prueba en procedimientos judiciales a una firma electrónica por el mero hecho de ser una firma electrónica o porque no cumpla los requisitos de la firma electrónica cualificada».
- Art. 25.2: «Una firma electrónica cualificada tendrá un efecto jurídico equivalente al de una firma manuscrita».

**Verificado: no hay exigencia de firma cualificada para las actas.** Se ha buscado en todo el texto de la LO 1/2002 y del Real Decreto 949/2015. Ninguno dice qué tipo de firma llevan las actas ordinarias ni exige firma cualificada. La LO 1/2002 solo exige firma para el acta fundacional (art. 6.1.d). El Real Decreto 949/2015 sí exige firmas en algunos documentos que se presentan: la de los titulares entrantes y salientes de la junta (art. 52.1.f) y la del presidente y el secretario en el texto de los estatutos modificados (arts. 46.2.b y 50.b).

**Interpretación.** Para el libro de actas rige, por tanto, el art. 27.4 de los Estatutos, que permite la firma electrónica sin fijar su tipo. La Secretaría-Tesorería levanta el acta y la Presidencia la visa (arts. 25 y 23).

**Verificado: lo que se presenta al Registro.** La Ley 39/2015, del Procedimiento Administrativo Común, está vigente. Su texto consolidado es [BOE-A-2015-10565](https://www.boe.es/buscar/act.php?id=BOE-A-2015-10565), actualizado el 19/11/2026. El art. 10 lo modificaron el Real Decreto-ley 14/2019 y la Ley 11/2022 ([BOE-A-2022-10757](https://www.boe.es/buscar/act.php?id=BOE-A-2022-10757)), esta última en el apartado 2.c.
- Art. 14.2: «estarán obligados a relacionarse a través de medios electrónicos con las Administraciones Públicas […] a) Las personas jurídicas».
- Art. 10.1: «Los interesados podrán firmar a través de cualquier medio que permita acreditar la autenticidad de la expresión de su voluntad y consentimiento, así como la integridad e inalterabilidad del documento».
- Art. 10.2.a, entre los sistemas válidos: «Sistemas de firma electrónica cualificada y avanzada basados en certificados electrónicos cualificados de firma electrónica expedidos por prestadores incluidos en la "Lista de confianza de prestadores de servicios de certificación"».
- La letra c) del mismo apartado admite otros sistemas que la Administración considere válidos, previo registro como usuario.

**Verificado: valor como prueba.** La Ley 6/2020 de servicios electrónicos de confianza ([BOE-A-2020-14046](https://www.boe.es/buscar/act.php?id=BOE-A-2020-14046), consolidado actualizado el 20/12/2025), en su art. 3.2, remite a la Ley de Enjuiciamiento Civil, art. 326 ([BOE-A-2000-323](https://www.boe.es/buscar/act.php?id=BOE-A-2000-323), consolidado actualizado el 30/11/2026):
- Con un servicio de confianza **no cualificado**, si se impugna el documento, se aplica el apartado 2: quien lo presenta «podrá pedir el cotejo pericial de letras o proponer cualquier otro medio de prueba que resulte útil y pertinente al efecto», y si no se puede deducir su autenticidad, «el tribunal lo valorará conforme a las reglas de la sana crítica» (apartados 2 y 3).
- Con uno **cualificado**, «se presumirá que el documento reúne la característica cuestionada y que el servicio de confianza se ha prestado correctamente si figuraba, en el momento relevante a los efectos de la discrepancia, en la lista de confianza de prestadores y servicios cualificados», y la comprobación corre a cargo de quien impugna (apartado 4).

**Interpretación.**
- **Firma de git.** Una firma de commit en git, con la clave SSH o GPG de la persona, encaja con bastante probabilidad en la firma electrónica simple. Solo sería avanzada si cumple las cuatro letras del art. 26.1, por ejemplo si:
  - cada clave es de una sola persona;
  - la vinculación entre clave y persona queda documentada;
  - la clave está en un dispositivo bajo su control exclusivo, como una llave física.
- **Passkey.** Una passkey sirve para autenticarse, no para firmar un documento, salvo que el sistema la use para firmar el hash del acta.
- No se ha encontrado ninguna fuente oficial que clasifique estos mecanismos (búsqueda en EUR-Lex y en la web de la AEPD el 02/12/2026). WebAuthn aparecía en el Reglamento de Ejecución (UE) 2024/2979, como especificación para generar seudónimos en la cartera europea de identidad digital, no como firma. El Reglamento de Ejecución (UE) 2026/1731 ([CELEX 32026R1731](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32026R1731)), en vigor desde el 11/08/2026, lo quitó: «En el artículo 14 se suprime el apartado 1» y «Se suprime el anexo V». Hoy no figura en ninguna norma cotejada.
- **Consecuencia práctica:**
  - El libro de actas puede firmarse con firma simple o avanzada (Estatutos, art. 27.4). Si alguien impugna un acta, la asociación tendrá que proponer prueba de que es auténtica.
  - Lo que se presenta al Registro lo firma quien representa a la asociación con un sistema que la Administración acepte. Lo más seguro es un certificado cualificado, como el de la FNMT. Esto incluye la solicitud y el certificado del acta, que lleva además las firmas de los titulares entrantes y, en su caso, de los salientes (Real Decreto 949/2015, art. 52.1.f).

**Verificado en parte (sede electrónica del Ministerio del Interior, leída el 02/12/2026).** El trámite [Registro Nacional de Asociaciones: solicitud de trámites sobre asociaciones inscritas](https://sede.interior.gob.es/portal/sede/tramites/detalle-tramite?id=47) pide «Nivel de acceso requerido: 3» y «Permite acceso persona jurídica: Sí». El acceso pasa por la pasarela Cl@ve, que ofrece Cl@ve Móvil (incluye Cl@ve PIN), DNIe o «Cualquier certificado electrónico cualificado», acceso de ciudadanos de la UE y Cl@ve permanente. La página de [sistemas de firma admitidos](https://sede.interior.gob.es/portal/sede/informacion-general/sistema-firmas) dice que «es necesario disponer de un certificado digital reconocido conforme el estándar ITU-T X.509 v3».

**NO VERIFICADO.**
- Qué sistema de firma se pide dentro del trámite para firmar la solicitud: solo se ve tras iniciar sesión.
- Si el enlace del trámite es el que corresponde: en una copia anterior de la página, el procedimiento se llama «Asociaciones- Inscripción de transformación de asociaciones».

## 5. El acta de un acuerdo sin sesión

**Verificado.** El Reglamento del Registro Mercantil (Real Decreto 1784/1996, [BOE-A-1996-17533](https://www.boe.es/buscar/act.php?id=BOE-A-1996-17533), consolidado actualizado el 26/06/2026; el art. 100 sin modificaciones) regula en su art. 100 el acta de los acuerdos adoptados por escrito y sin sesión:
- Apartado 1: se deja constancia de «los acuerdos adoptados, expresando el nombre de los socios o, en su caso, de los administradores, y el sistema seguido para formar la voluntad del órgano social de que se trate, con indicación del voto emitido por cada uno de ellos. En este caso, se considerará que los acuerdos han sido adoptados en el lugar del domicilio social y en la fecha de recepción del último de los votos emitidos».
- Apartado 2: «Si se tratare de acuerdos del órgano de administración adoptados por escrito y sin sesión, se expresará, además, que ningún miembro del mismo se ha opuesto a este procedimiento».

**Verificado (normas COVID citadas en el apartado 2).** El RDL 8/2020, art. 40.2, y el RDL 34/2020, art. 3.4, dicen lo mismo: «Será de aplicación a todos estos acuerdos lo establecido en el artículo 100 del Real Decreto 1784/1996, de 19 de julio, por el que se aprueba el Reglamento del Registro Mercantil, aunque no se trate de sociedades mercantiles». El primero alcanzó a los órganos de gobierno y de administración de las asociaciones desde el 18/03/2020 hasta el 31/12/2020; el segundo, solo a los de administración, desde el 27/01/2021 y durante 2021. Entre el 01/01/2021 y el 26/01/2021 ninguno de los dos lo cubría.

**Interpretación.** Este artículo se dicta para las sociedades mercantiles: habla de socios, administradores y domicilio social. Por lo cotejado, a los órganos de las asociaciones solo les alcanzó por esas remisiones; no se ha buscado otra vía (NO VERIFICADO).

**Interpretación: buena práctica.** Ninguna norma obliga a una asociación a seguirlo, pero el acta de un acuerdo sin sesión de la Junta (art. 27.3 de los Estatutos) debería recoger:
- el sistema seguido;
- el voto de cada cargo;
- la abstención de quien tenga conflicto de intereses (art. 28);
- la fecha del último voto, que es la fecha del acuerdo;
- que ningún miembro se opuso al procedimiento escrito;
- que se alcanzaron el quórum y la mayoría (art. 21.2), contando solo a los miembros no afectados si alguien se abstiene por conflicto de intereses (art. 28.3);
- la oposición expresa de quien la haga, que le sirve para no responder del acuerdo (LO 1/2002, art. 15.5).

## 6. Sellos de tiempo y cadenas de bloques

**Verificado (eIDAS, versión citada en el apartado 4).**
- Art. 3.33: un sello de tiempo electrónico son «datos en formato electrónico que vinculan otros datos en formato electrónico con un instante concreto, aportando la prueba de que estos últimos datos existían en ese instante».
- Art. 41.1: «No se denegarán efectos jurídicos ni admisibilidad como prueba en procedimientos judiciales a un sello de tiempo electrónico por el mero hecho de estar en formato electrónico o de no cumplir los requisitos de sello cualificado de tiempo electrónico».
- Art. 41.2: «Los sellos cualificados de tiempo electrónicos disfrutarán de una presunción de exactitud de la fecha y hora que indican y de la integridad de los datos a los que la fecha y hora estén vinculadas».
- Los requisitos técnicos del sello cualificado (art. 42.2) los desarrolla el Reglamento de Ejecución (UE) 2025/1929 de la Comisión, de 29 de septiembre de 2025 ([CELEX 32025R1929](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32025R1929)).

**Verificado: Directrices 02/2025 del EDPB sobre cadenas de bloques.** La [versión 2.0](https://www.edpb.europa.eu/system/files/2026-07/edpb_guidelines_202502_blockchain_v2_en.pdf) se adoptó el 07/07/2026 y solo está en inglés.
- Apdo. 52: si se guarda en la cadena un hash con sal o con clave, «the hash will also be considered personal data», y «the use of unsalted or unkeyed hashes should, in general, not be considered sufficient to guarantee the necessary level of confidentiality protection for storing personal data on a public blockchain». También dice que, borrada la clave o la sal, «the hash should not be linkable to the original data, provided that the algorithm has not been broken, the keys have not been compromised or leaked, and the salt was not leaked or poorly chosen».
- Apdo. 104: «It is therefore not advisable to register personal data in those forms [clear text, encrypted or hashed; el corchete es de este análisis] on a blockchain. Instead, personal data in those forms should be stored off-chain».
- Apdo. 53: un compromiso criptográfico calculado con un esquema que lo oculta todo («perfectly hiding») deja de servir para nada una vez borrados los datos y su testigo: «It will be neither possible to recover nor to recognise the original personal data».
- Las Directrices se dictan al amparo del art. 70.1.e del RGPD, que encarga al Comité emitir «directrices, recomendaciones y buenas prácticas».

**Verificado (RGPD, art. 4.1).** Dato personal es «toda información sobre una persona física identificada o identificable», y lo es la persona «cuya identidad pueda determinarse, directa o indirectamente».

**Interpretación.**
- **OpenTimestamps.** Un sello de OpenTimestamps sobre Bitcoin encaja en la definición de sello de tiempo del art. 3.33 y tiene el efecto mínimo del art. 41.1, pero no la presunción del 41.2. Que encaje es interpretación: no hay criterio oficial. Para un acta importante se puede añadir un sello cualificado.
- **Qué se ancla.** En una cadena pública nunca se ancla el hash en bruto de un documento con datos personales. Se ancla un compromiso: el hash del documento junto con un valor aleatorio secreto, o un HMAC con clave. El valor o la clave se guardan fuera de la cadena, con el documento. Si se borran, lo anclado queda sin vínculo con nadie, siempre que el algoritmo siga siendo seguro y el valor no se haya filtrado ni esté mal elegido (apdo. 52). Mientras se conserva el valor secreto, el compromiso sigue siendo dato personal (apdo. 52). Y el sello solo prueba algo mientras se conserve ese valor: el plazo de conservación del secreto decide a la vez cuándo se puede borrar y cuánto dura la prueba.
- **Las actas que solo nombran cargos también tienen datos personales.** En una Junta de tres, decir «la Presidencia» o «la Secretaría-Tesorería» identifica de forma indirecta a una persona. Por eso la regla del compromiso se aplica también a las actas.
- **La AEPD.** Su nota técnica «Proof of concept: Blockchain and the right to erasure» (noviembre de 2024, [PDF](https://www.aepd.es/guias/Tech-note-blockchain.pdf)) no analiza el anclaje de compromisos en una cadena pública. Recuerda que «technical impossibility cannot be invoked to justify non-compliance» y que «it must be demonstrated that there is no personal data in the Blockchain/table or in other data structures».

## 7. El voto nominal y la protección de datos

**Verificado.** El RGPD (Reglamento (UE) 2016/679, [CELEX 32016R0679](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32016R0679)) tiene correcciones de errores y un acto modificativo: el Reglamento (UE) 2026/2835 ([CELEX 32026R2835](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:32026R2835)), publicado el 29/12/2026 y en vigor desde el 18/01/2027 (cotejado el 30/12/2026). Cambia los arts. 4 (puntos 27 y 28), 30.5, 40.1 y 42.1, no los apartados que se citan aquí; el del art. 30.5 afecta al registro de actividades (P-013). Su art. 6.1 admite, entre otras bases:
- «c) el tratamiento es necesario para el cumplimiento de una obligación legal aplicable al responsable del tratamiento»;
- «f) el tratamiento es necesario para la satisfacción de intereses legítimos perseguidos por el responsable del tratamiento […]».

La Ley Orgánica 3/2018 (LOPDGDD, [BOE-A-2018-16673](https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673), consolidado actualizado el 08/10/2026), art. 8.1, solo admite la obligación legal «cuando así lo prevea una norma de Derecho de la Unión Europea o una norma con rango de ley».

La LO 1/2002, art. 15:
- Apartado 4: los miembros de los órganos responden «por los acuerdos que hubiesen votado».
- Apartado 5: «Cuando la responsabilidad no pueda ser imputada a ningún miembro o titular de los órganos de gobierno y representación, responderán todos solidariamente […], a menos que puedan acreditar que no han participado en su aprobación y ejecución o que expresamente se opusieron a ellas».

**Verificado (AEPD, por analogía).** No hay informe de la AEPD sobre el voto nominal en las actas de una asociación. El más cercano es el [informe 2016-0346](https://www.aepd.es/documento/2016-0346.pdf), sobre las actas de un comité de empresa: «el nombre y apellidos de los miembros del comité de empresa, e igualmente el sentido de la votación. Ambos pueden considerarse datos personales». Admite comunicarlos en las actas porque una ley sectorial y el reglamento de procedimiento del comité lo prevén, y lo limita a «nombre y apellidos de los asistentes-miembros del comité de empresa y al sentido de su voto». Aplica la ley de protección de datos anterior, ya derogada.

**Interpretación.** Ni una norma ni la autoridad de control fijan la base para una asociación.
- **Para el acta:** la obligación legal de llevar el libro de actas (LO 1/2002, art. 14.1, que tiene rango de ley).
- **Para el sentido del voto de cada cargo:** el interés legítimo. Se apoya en el art. 15: los miembros responden «por los acuerdos que hubiesen votado» (apartado 4) y, cuando la responsabilidad es solidaria, dejar constancia de un voto en contra protege a quien lo emite (apartado 5).
- **Categorías especiales (art. 9 del RGPD).** No se aplican en general: los fines de la asociación (art. 3 de los Estatutos) no son políticos, filosóficos, religiosos ni sindicales, y los votos de la Junta tratan asuntos de gestión. Si un asunto concreto puede revelar opiniones o convicciones de quien vota, se revisa antes de registrar su voto.
- **Lo que hace falta:**
  - informar a los miembros;
  - documentar la ponderación del interés legítimo;
  - fijar un plazo de conservación;
  - incluir el tratamiento en el registro de actividades (P-013);
  - si la herramienta la aloja un tercero, firmar con él un contrato de encargo.
- **Publicar el voto de cada cargo fuera de la asociación** (por ejemplo, en la plataforma de transparencia) necesita su propio análisis, que no está hecho. Se relaciona con P-006.

## 8. Qué queda NO VERIFICADO

- Qué sistema de firma pide la sede electrónica del Ministerio dentro del trámite (apartado 4).
- El resultado de la evaluación que la Comisión tenía que hacer antes del 21/05/2026 sobre las firmas avanzadas (eIDAS, art. 26.2). En EUR-Lex no hay ningún acto de ejecución basado en ese artículo. Hay uno relacionado, con otra base: el Reglamento de Ejecución (UE) 2026/248, sobre los formatos de firma avanzada que tiene que reconocer el sector público.
- Algún criterio de CCN-CERT, ENISA o el supervisor español de servicios de confianza sobre la firma de git, las passkeys u OpenTimestamps. En EUR-Lex y en la AEPD no hay ninguno.
