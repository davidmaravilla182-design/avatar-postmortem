# Reloj checador obligatorio: investigación regulatoria (México)

> Fecha de corte: 25 de diciembre de 2026 (primera versión: 3 de noviembre de 2026).
>
> **Novedad 16/12/2026:** la STPS publicó en el DOF las disposiciones de carácter general del registro electrónico de jornada. **25/12/2026:** la sección 4.1 ya está **verificada contra el texto íntegro del DOF**; la transcripción está en [fuentes/dof-2026-12-16-disposiciones-registro-jornada.md](fuentes/dof-2026-12-16-disposiciones-registro-jornada.md).
> Alcance: **solo fuentes oficiales** (DOF, Cámara de Diputados, Senado de la República, STPS / gob.mx, SIL-Segob).
> Nota de método: desde este entorno no se pudo abrir directamente dof.gob.mx ni gob.mx (bloqueo de red). La información se obtuvo de los documentos oficiales indexados por búsqueda (texto del decreto en el PDF de la Cámara de Diputados, dictamen y minuta del Senado, comunicados oficiales y la página de preguntas frecuentes de la STPS). **Antes de usar esto para decisiones legales o de producto, cotejar la redacción literal con el DOF del 1 de mayo de 2026.**

---

## 1. Resumen ejecutivo

- El "reloj checador obligatorio" es la nueva **obligación patronal de registrar electrónicamente la jornada de cada persona trabajadora** (hora de inicio y fin) y de entregarlo a la autoridad cuando lo pida.
- Se creó con la **reforma a la Ley Federal del Trabajo (LFT) publicada en el DOF el 1 de mayo de 2026** (Reforma 52 a la LFT), ley secundaria de la reforma constitucional que reduce la jornada de 48 a 40 horas.
- Ubicación legal: **art. 132, fracción XXXIV de la LFT**. Sanción: **art. 994, fracción IV Bis: multa de 250 a 5,000 UMA**.
- **Fecha clave: 1 de enero de 2027.** El transitorio Quinto dispone que las disposiciones de carácter general de la STPS sobre el registro entran en vigor en esa fecha.
- **Disposiciones de la STPS publicadas (DOF 16/12/2026), vigentes desde el 01/01/2027.** Lo principal:
  - **Calendario escalonado:** grandes empresas (251 o más) desde el 01/05/2027, medianas desde el 01/01/2029 y pequeñas desde el 01/01/2030.
  - **15 supuestos de excepción:** microempresas, varios trabajos especiales, vendedores fuera del domicilio y trabajadores de confianza o directivos.
  - **Datos obligatorios:** RFC o registro patronal, CURP y puesto.
  - **Exportación** en JSON o CSV, y PDF.
  - **Requisitos del sistema:** inalterabilidad, trazabilidad, no repudio y registro alternativo ante fallas.
  - **Conservación:** último año y un año tras la baja.
  - **Contratos:** obligación de ajustar los contratos para incorporar el sistema. Ver sección 4.1.
- El registro **hace prueba plena** (en un juicio laboral) **si se acredita que fue acordado** entre trabajador y empleador. Esto tiene un gran impacto en litigios por horas extra.

---

## 2. Contexto: la reforma de 40 horas

### 2.1 Reforma constitucional (art. 123)
- **DOF 3 de marzo de 2026** (edición vespertina): decreto que reforma las fracciones IV y XI del Apartado A del art. 123 constitucional. Entró en vigor al día siguiente.
- Establece la reducción gradual a 40 horas semanales sin reducir el salario, al menos un día de descanso por cada seis días de trabajo, y el pago de horas extra con 100 % adicional.
- Fue aprobada en la Cámara de Diputados el 25 de febrero de 2026 y el Senado emitió la declaratoria de aprobación.

### 2.2 Reforma a la LFT (ley secundaria)
- **DOF 1 de mayo de 2026** (edición vespertina). La Cámara de Diputados la registra como "Reforma 52: Ley Federal del Trabajo. DOF 01-05-2026".
- Aprobación: Senado (104 votos a favor en lo general; 87 a favor y 18 en contra en lo particular). Cámara de Diputados por unanimidad (441 votos, 22 de abril de 2026).
- **Artículo Único:** *"Se reforman los artículos 59; 61; 66; 68; 69 y 71, segundo párrafo; se adicionan un segundo párrafo al artículo 58; y la fracción XXXIV al artículo 132"*, además de la fracción IV Bis al art. 994 (sanción).
- **Entrada en vigor del decreto:** 1 de mayo de 2026.

### 2.3 Calendario de reducción gradual (art. 59 y transitorios)
Aplica a partir del 1 de enero de cada año:

| Año  | Jornada máxima semanal | Tope de horas extra semanales (art. 66) |
|------|------------------------|-----------------------------------------|
| 2026 | 48 h                   | 9 h                                     |
| 2027 | 46 h                   | 9 h                                     |
| 2028 | 44 h                   | 10 h                                    |
| 2029 | 42 h                   | 11 h                                    |
| 2030 | 40 h                   | 12 h                                    |

- **Transitorio Tercero:** del 1 de mayo al 31 de diciembre de 2026 es el periodo para que empleadores y trabajadores ajusten sus procesos.
- La reducción **no puede implicar disminución** de sueldos, salarios ni prestaciones.

### 2.4 Horas extraordinarias (arts. 66 y 68 reformados)
- **Art. 66:** *"La jornada de trabajo podrá prolongarse por circunstancias extraordinarias. En estos casos, se abonará como salario por este tiempo un cien por ciento más de lo fijado para las horas ordinarias."* *"El trabajo extraordinario no excederá de doce horas en una semana, las cuales podrán distribuirse en hasta cuatro horas diarias, en un máximo de cuatro días en ese periodo."* (12 h es el tope final, que se alcanza en 2030; ver la tabla).
- **Art. 68:** el tiempo extra que supere el art. 66 *"no podrá ser mayor de cuatro horas a la semana y obliga a la persona empleadora a pagar un 200 por ciento más"*. *"La suma de las jornadas ordinaria y extraordinaria, en ningún caso podrá ser mayor a 12 horas diarias."*
- **Art. 58, segundo párrafo (nuevo):** según los documentos legislativos, la jornada podrá **distribuirse de común acuerdo** entre la persona empleadora y la trabajadora. *(No se obtuvo la redacción literal; hay que verificarla en el DOF).*

> Por qué importa para el reloj checador: con topes semanales y diarios distintos, que además cambian cada año, y con un pago al 100 % y al 200 %, el registro electrónico se vuelve la herramienta para **probar** el cumplimiento y **calcular** el pago.

---

## 3. La obligación del registro electrónico ("reloj checador")

### 3.1 Texto legal (art. 132, fr. XXXIV LFT)
Obligación de las personas empleadoras:

> *"Registrar de manera electrónica la jornada laboral de cada persona trabajadora, incluyendo el horario de inicio y finalización; así como proporcionarlo a la autoridad cuando se le requiera."*

> *"La Secretaría del Trabajo y Previsión Social expedirá las disposiciones de carácter general que determinen el ámbito de aplicación y excepción a la obligación establecida en esta fracción."*

> *"El contenido del registro electrónico hará prueba plena si se acredita que fue acordado entre la persona trabajadora y empleadora."*

### 3.2 Elementos de la obligación
| Elemento | Qué dice la ley | Qué falta definir (STPS) |
|---|---|---|
| Sujeto obligado | Personas empleadoras | El ámbito de aplicación y las excepciones (p. ej., por sector o tamaño) |
| Medio | **Electrónico** (no basta papel ni libreta) | La tecnología admisible, si se acepta biométrico, app, web o GPS, y los requisitos de integridad |
| Contenido mínimo | Inicio y fin de la jornada de **cada** persona trabajadora | Si también se registran pausas, comida, horas extra o ubicación |
| Entrega | A la autoridad **cuando se le requiera** (inspección) | El formato de entrega, el plazo y el periodo de conservación |
| Valor probatorio | **Prueba plena** si fue **acordado** entre las partes | Cómo se acredita ese acuerdo (firma, aceptación electrónica, contrato o reglamento interior) |

### 3.3 Para qué la creó el legislador
- Según la STPS (preguntas frecuentes sobre la reducción a 40 horas): para vigilar la jornada de 40 horas *"se fortalece la inspección federal al adicionar como obligación de las personas empleadoras el registro electrónico de la jornada laboral"*, y la STPS *"emitirá las disposiciones que regularán este registro"*.
- Según el dictamen del Senado: *"considerando las diferencias y capacidades de los distintos sectores, se estima necesario precisar el alcance y excepciones a esta obligación"*. Por eso el detalle se delegó a la STPS.
- En el debate, el senador Raymundo Bolaños advirtió que la reforma *"delega demasiados elementos a la Secretaría del Trabajo"*.

### 3.4 Sanción (art. 994, fr. IV Bis LFT)
- Multa de **250 a 5,000 UMA** a la persona empleadora obligada que incumpla el art. 132, fr. XXXIV.
- Referencia: con la UMA diaria de 2026 (≈ $117 MXN; confirmar el valor vigente en INEGI/DOF), el rango es de ≈ $29,000 a ≈ $586,000 MXN **por infracción**. La autoridad gradúa la multa (art. 992 LFT: por trabajador afectado, gravedad, capacidad económica y reincidencia), así que la exposición puede multiplicarse.

### 3.5 Vigencia: cuándo es exigible
- El decreto está vigente desde el **1 de mayo de 2026**.
- **Transitorio Quinto:** *"las disposiciones de carácter general a que se refiere la fracción XXXIV del artículo 132 de la Ley Federal del Trabajo, entrarán en vigor a partir del 1 de enero de 2027."*
- Lectura práctica: la obligación es exigible **a partir del 1 de enero de 2027**, conforme a las reglas que publique la STPS. Como la ley delega el *ámbito de aplicación y las excepciones*, el alcance real (quién sí y quién no) depende de esas disposiciones.

---

## 4. Estado al 21 de diciembre de 2026

Revisado cada semana desde el 9 de noviembre de 2026. **El 16 de diciembre de 2026 la STPS publicó sus disposiciones en el DOF.** Su contenido, verificado contra el texto íntegro, se resume en la sección 4.1.

| Pieza | Estado |
|---|---|
| Reforma constitucional art. 123 | Publicada (DOF 03/03/2026), vigente |
| Reforma LFT (incl. art. 132 fr. XXXIV y art. 994 fr. IV Bis) | Publicada (DOF 01/05/2026), vigente |
| Disposiciones generales de la STPS sobre el registro electrónico | **Publicadas en el DOF el 16/12/2026**: *"Disposiciones de carácter general que determinan el ámbito de aplicación y excepción del Registro Electrónico de la Jornada Laboral"* ([SIDOF, nota 5807804](https://sidof.segob.gob.mx/notas/5807804) · [documento fuente](https://sidof.segob.gob.mx/notas/docFuente/5807804) · [DOF popup](https://dof.gob.mx/nota_detalle_popup.php?codigo=5807804)). Firmadas el 08/12/2026. Entrada en vigor: 01/01/2027 (transitorio Primero), con implementación escalonada por tamaño de empresa (transitorio Segundo). Contenido en la sección 4.1 No se encontró anteproyecto previo en CONAMER |
| NOM-005-STPS-2025 (DOF 24/11/2026) | Es de **sustancias químicas peligrosas**; no regula el registro de jornada |
| Programa Nacional de Infraestructura de la Calidad 2026 (DOF 24/02/2026) | Las NOM de la STPS que programa son de seguridad e higiene; **ninguna NOM de registro de jornada** |
| Programa de Inspección 2026 de la STPS | Prioriza seguridad y salud, condiciones generales de trabajo, subcontratación, capacitación e injerencia patronal; no menciona el registro electrónico |
| Estímulos fiscales por la reducción de jornada | Solo **iniciativas** (enero y febrero de 2026); no hay decreto publicado |
| Ley Federal de los Trabajadores al Servicio del Estado (apartado B) | Sin reforma de 40 horas ni de registro electrónico; la obligación es solo para el apartado A (LFT) |
| Acuerdo STPS del DOF 17/07/2026 | Es de **simplificación de trámites** de la STPS; **no** regula el registro de jornada |
| Iniciativa del 22/09/2026 (fr. XXXV art. 132, licencia para víctimas de violencia) | Solo iniciativa; no cambia la fr. XXXIV |
| Iniciativa del 14/04/2026 (Quinto Transitorio al decreto constitucional) | Solo iniciativa; sin aprobación confirmada |

### 4.1 Contenido de las disposiciones (DOF 16/12/2026), verificado

> Verificado el 25/12/2026 contra el texto íntegro del DOF (nota 5807804), con la página guardada por David. Transcripción completa: [fuentes/dof-2026-12-16-disposiciones-registro-jornada.md](fuentes/dof-2026-12-16-disposiciones-registro-jornada.md).
>
> **Correcciones respecto a la versión del 21/12, que se basaba en extractos:**
> - La lista de excepciones es **más amplia**.
> - El plazo de 15 días se cuenta **desde la fecha del registro**.
> - Los formatos de exportación **sí están definidos**.
> - Hay una obligación expresa de **ajustar los contratos**.

**Estructura.** Doce disposiciones y dos transitorios:

| Disposición | Tema |
|---|---|
| 1ª | Objeto |
| 2ª | Glosario |
| 3ª | Alcance |
| 4ª | Contenido del registro |
| 5ª | Excepciones |
| 6ª | Consulta y aclaración |
| 7ª | Elementos del sistema |
| 8ª | Conservación |
| 9ª | Características de los documentos |
| 10ª | Biometría |
| 11ª | Implementación |
| 12ª | Interpretación |

Se expiden con fundamento en el art. 132 fr. XXXIV y el **Sexto Transitorio** del decreto de la LFT. Están fechadas el 8 de diciembre de 2026.

**Vigencia y calendario** (transitorios)
- Primero: *"Las presentes disposiciones entrarán en vigor a partir del 1 de enero de 2027."*
- Segundo, calendarización:

| Desde | Tamaño de empresa |
|---|---|
| 1 de mayo de 2027 | Grandes (a partir de 251 personas trabajadoras) |
| 1 de enero de 2029 | Medianas (51 a 250) |
| 1 de enero de 2030 | Pequeñas (11 a 50) |

**Alcance (3ª)**
- *"Las presentes Disposiciones son de observancia obligatoria para todas las personas empleadoras con excepción de las establecidas en la Disposición Quinta."*
- La empresa debe *"proporcionar a la Autoridad Laboral el documento electrónico que contenga los datos de identificación y el registro [...] cuando le sea requerido"*.
- La "autoridad laboral" incluye a la STPS **o su equivalente en las entidades federativas** (2ª, fr. I).

**Contenido del registro (4ª)**
1. Fecha, hora de inicio y de finalización, **horas ordinarias, horas extraordinarias, incidencias** y, en su caso, periodos de descanso.
2. Nombre o razón social de la empresa, **RFC o registro patronal**.
3. Nombre de la persona trabajadora, **CURP**, **puesto o categoría**.

"Incidencia" (2ª, fr. VIII) incluye fallas técnicas, omisiones de marcación, corrección de inconsistencias, inasistencias justificadas, vacaciones, incapacidades y comisiones, entre otras.

**Excepciones (5ª).** Están exceptuadas de la aplicación obligatoria:

| Fr. | Supuesto |
|---|---|
| I | **Micro empresas: "centros de trabajo que empleen de 1 a 10 personas trabajadoras"** |
| II | Trabajo de los buques |
| III | Tripulaciones aeronáuticas |
| IV | Trabajo ferrocarrilero |
| V | Autotransporte |
| VI | Maniobras de servicio público |
| VII | Deportistas profesionales |
| VIII | Artistas, intérpretes o ejecutantes, productores y directores de producción ejecutiva |
| IX | Trabajo a domicilio |
| X | Trabajadoras del hogar |
| XI | Industria familiar |
| XII | Desarrollos mineros en prospección y preparación |
| XIII | Plataformas marítimas |
| XIV | Agentes de comercio y de seguros, vendedores, viajantes, propagandistas, impulsores o promotores de ventas que trabajen **fuera del domicilio del empleador** |
| XV | **Trabajadores de confianza (art. 9 LFT)** y quienes tengan categoría de Director, Gerente, Administrador, Contralor, Auditor, Subdirector, Jefe o Encargado de Departamento y Supervisores de área, por su autonomía efectiva sobre su tiempo |

Las fracciones II a XI remiten a capítulos del Título Sexto de la LFT. Además:
- *"La presente Disposición se refiere única y exclusivamente a la excepción de cumplir con la obligación de registrar de manera electrónica la jornada laboral, y no modifica las obligaciones de observar sus límites, descansos, tiempo extraordinario, conservación documental o cualquier otra prevista en la Ley."*
- *"Las personas empleadoras exceptuadas podrán adoptar voluntariamente un sistema electrónico de registro de jornada."*

**Consulta y aclaración (6ª)**
- El trabajador puede consultar sus registros y pedir aclaración o corrección *"dentro de los 15 días siguientes contados a partir de la fecha en que se haya realizado el registro"*.
- Esto se hace *"de acuerdo con el contrato individual de trabajo, el contrato colectivo de trabajo o el reglamento interior de trabajo"*.

**Elementos mínimos del sistema (7ª)**
- Rige la **neutralidad tecnológica**: cada centro de trabajo elige, compra o desarrolla su sistema.
- Lo que el sistema debe tener como mínimo:
  - I. Registro de la identificación de cada trabajador en una base de datos, *"incorporando de manera automática la fecha y hora exacta de cada evento"*.
  - II. Identificación individual por biometría, tarjetas o credenciales, certificados digitales, **dispositivos móviles**, códigos de verificación, bitácoras digitales *"o cualquier otro mecanismo equivalente"*.
  - III. Respaldo, conservación e integridad que garanticen **inalterabilidad y trazabilidad**.
  - IV. Medidas de seguridad administrativas, físicas y técnicas conforme a la LFPDPPP.
  - V. *"documentos electrónicos en formato [...] (.JSON) o [...] (.CSV) y formato de documento portátil (.PDF)"*. Es decir, **PDF más JSON o CSV**.
  - VI. **Registro alternativo** ante fallas de conectividad o de energía, imposibilidad del trabajador u otra incidencia. Esos registros se incorporan *"tan pronto como se restablezcan las condiciones de operación, preservando su integridad, trazabilidad y evidencia de la fecha y hora en que fueron originalmente generados"*.

**Conservación (8ª)**
- *"La información contenida en el Registro Electrónico deberá resguardarse por lo menos, durante el último año y un año después de que se extinga la relación laboral."*

**Características de los documentos (9ª)**
- **Autenticidad:** el documento refleja su origen, la identidad del emisor y su vínculo con el sistema.
- **Integridad:** completo e inalterable desde que se genera; los cambios quedan registrados y son trazables.
- **Confidencialidad:** protección contra consulta, uso o divulgación no autorizados.
- **No repudio:** *"la generación, modificación, validación o cualquier otra acción realizada sobre un registro electrónico pueda ser atribuida de manera verificable a la persona que la efectuó"*.

**Biometría (10ª)**
- Se permite si es estrictamente necesaria. Los datos biométricos *"tendrán el carácter de datos personales sensibles"*, quedan sujetos a la LFPDPPP y está prohibido usarlos para otros fines.
- Antes de usarla hay que informar al trabajador mediante el **aviso de privacidad**.

**Implementación (11ª)**
- I. *"Cada empresa deberá realizar las adecuaciones necesarias a sus contratos de trabajo y, en su caso, a los contratos colectivos de trabajo, para incorporar la obligación del uso de un sistema de registro electrónico [...] y definir la forma de su implementación."*
- II. En jornada **híbrida**, el sistema debe registrar tanto lo presencial como el **teletrabajo**.
- III. Todos los trabajadores deben ser **capacitados** para registrar entrada y salida, generar incidencias y consultar su información.

**Interpretación (12ª).** Lo no previsto lo resuelve la STPS.

**Lo que las disposiciones NO dicen**
- No definen cómo se acredita el "acuerdo" para la prueba plena del art. 132 fr. XXXIV. Lo más cercano es la 11ª fr. I: incorporar el sistema en los contratos y definir su implementación. Leído junto con la ley, el contrato individual o colectivo modificado parece la vía natural para acreditar el acuerdo. Esto es **interpretación propia**; consultar con un abogado.
- No crean una plataforma de envío ni una certificación u homologación de sistemas: la entrega es **a requerimiento**.
- No exigen sello de tiempo NOM-151 ni firma electrónica avanzada. Piden autenticidad, integridad y no repudio sin fijar la tecnología.
- No dicen si el umbral de 1 a 10 trabajadores se mide **por centro de trabajo** (como dice la fr. I de la 5ª) o **por empresa** (como dice el calendario del transitorio Segundo). Es una ambigüedad relevante para empresas con muchas sucursales pequeñas.

Lugares para vigilar:
- DOF: búsqueda por "registro electrónico de la jornada" / "STPS" / "disposiciones de carácter general".
- CONAMER: los anteproyectos regulatorios de la STPS suelen pasar por consulta pública antes de publicarse.
- gob.mx/stps y reformalaboral.stps.gob.mx.

---

## 5. Antecedente: el reloj checador ya existía, pero no era obligatorio en general
- En el sector público ya había reglas internas de asistencia con relojes o sistemas electrónicos (p. ej., las Condiciones Generales de Trabajo de la propia STPS y el Reglamento de Asistencia de la Secretaría de Salud). Solo aplican a sus servidores públicos.
- En el sector privado, hasta esta reforma el control de asistencia era **práctica voluntaria**, aunque útil como prueba. La LFT ya impone al patrón la carga de probar la jornada en juicio (arts. 784 y 804, documentos que debe conservar). La novedad es que ahora el registro es **obligatorio, electrónico y exigible por inspección**.
- Un blog del Gobierno de Guanajuato (Puerto Interior, abril de 2026) compara la medida con otros países donde el registro de jornada ya es exigible.

---

## 5 bis. Marco que ya aplica mientras la STPS publica sus reglas

Aunque faltan las disposiciones de la STPS, otras normas oficiales vigentes ya marcan cómo debe funcionar un registro de jornada:

**a) Ley Federal del Trabajo, en juicio (arts. 784, 804 y 805).** El patrón debe conservar y exhibir los controles de asistencia. Si no lo hace, se presumen ciertos los hechos que alegue el trabajador. Según la Suprema Corte, el patrón carga con la prueba de la jornada ordinaria y de las horas extra hasta 9 por semana, y el trabajador con las que excedan ese tope (criterio derivado de la reforma de 2012; [contradicción de tesis 351/2015](https://www2.scjn.gob.mx/juridica/engroses/2/2015/4/2_191406_3103.doc), [tesis 207780](https://sjf2.scjn.gob.mx/detalle/tesis/207780)). *Por confirmar:* si ese tope de 9 horas cambia con los nuevos límites de horas extra de la reforma 2026.

**b) Ley Federal de Protección de Datos Personales en Posesión de los Particulares** (nueva ley, DOF 20/03/2025; última reforma DOF 14/11/2025).
- Art. 8: los datos **sensibles** requieren consentimiento **expreso y por escrito** (firma autógrafa, electrónica u otro mecanismo de autenticación), y una base de datos sensibles solo se justifica para finalidades legítimas y concretas.
- Art. 9: no se requiere consentimiento cuando los datos se necesitan para cumplir obligaciones de una relación jurídica o una disposición legal. El registro de jornada, al ser obligación legal, probablemente entra aquí. La biometría (huella, rostro) sigue siendo dato sensible.
- No procede el derecho de oposición cuando el tratamiento es necesario para cumplir una obligación legal.
- Implicación: registrar entrada y salida **no requiere consentimiento**, pero usar **biometría o geolocalización** sí conviene respaldarlo con consentimiento escrito y aviso de privacidad. Así lo leo; no hay criterio oficial específico.

**c) Inspección federal del trabajo.** Los [Lineamientos Operativos de Inspección Federal del Trabajo](https://www.gob.mx/stps/documentos/lineamientos-operativos-en-materia-de-inspeccion-federal-del-trabajo-que-debe-aplicar-el-personal-inmerso-en-el-proceso-de-inspeccion) (aviso DOF 11/06/2025) y el Reglamento General de Inspección del Trabajo y Aplicación de Sanciones regulan cómo se hacen las visitas. No han sido modificados para el registro electrónico. Según la STPS, el registro servirá para que la autoridad tenga "mayores elementos para realizar labores de inspección" (boletín 91/26).

**d) VELAVO** ([pvlv.stps.gob.mx](https://pvlv.stps.gob.mx/)): los centros de trabajo que declaran voluntariamente que cumplen la normativa no reciben inspecciones ordinarias durante un año. Un software de registro podría ayudar a preparar esa autoevaluación.

**e) Agenda Regulatoria 2026 de la STPS** ([folio AR-260115-186](https://www.herramientasregulatorias.gob.mx/AgendaRegulatoria?Id_agenda=20&tab=tab2), consulta del 25/02 al 10/03/2026): el listado está en un Excel que no pude abrir; no confirmé si incluye las disposiciones del registro.

---

## 6. Implicaciones (análisis propio, no son fuente oficial)

Para un producto de reloj checador, esto es lo que la ley ya permite inferir y lo que conviene diseñar desde ya:
1. **Registro por trabajador** con entrada y salida y sello de tiempo confiable. Es el mínimo legal.
2. **Exportación para inspección** ("proporcionarlo a la autoridad cuando se le requiera"). Conviene un reporte por periodo y por trabajador.
3. **Mecanismo de acuerdo/aceptación del trabajador** para que el registro alcance *prueba plena*. Es probablemente el diferenciador más valioso: aceptación electrónica de los registros o de la política de registro.
4. **Motor de reglas configurable por año** (topes 2026–2030 de jornada y horas extra, 100 % y 200 %, máximo de 12 h diarias, distribución pactada del art. 58).
5. **Inmutabilidad y bitácora de cambios.** Si las disposiciones de la STPS exigen integridad, un registro editable sin rastro perdería valor probatorio.
6. **Datos personales:** si se usa biometría o geolocalización, aplica la Ley Federal de Protección de Datos Personales en Posesión de los Particulares (2025). Habrá que preparar el aviso de privacidad y el consentimiento, y revisar si son datos sensibles.
7. **No casarse con una tecnología** hasta conocer las disposiciones de la STPS, que podrían fijar requisitos técnicos o excepciones (por ejemplo, para micronegocios).

**Ajustes tras las disposiciones del 16/12/2026** (verificados contra el texto íntegro el 25/12/2026):
- **Mercado y calendario.** El primer mercado obligado son las **grandes empresas (251 o más), desde el 01/05/2027**. Las medianas llegan en 2029 y las pequeñas en 2030. Las micro quedan fuera, pero pueden adoptarlo voluntariamente: venta "preventiva" para litigios.
- **Clasificación de personal.** El sistema debe marcar a quién aplica: puestos directivos exceptuados y trabajos especiales. La exención no quita los topes de jornada, así que conviene seguir calculándolos.
- **Bitácora inalterable** (append-only, con firma o hash encadenado y sello de tiempo). Ninguna corrección borra el dato original: se registra como un evento nuevo con su autor y su motivo.
- **Portal del trabajador.** Consulta de registros y **solicitud de aclaración dentro de los 15 días siguientes a la fecha del registro** (6ª), con su propio rastro.
- **Teletrabajo e híbrido** (11ª fr. II) y **capacitación** de todos los trabajadores (11ª fr. III): conviene incluir material de capacitación y constancia de que cada trabajador la recibió.
- **Modo sin conexión.** Captura local cuando falle la red o la energía, y sincronización posterior **conservando la hora original**, con marca de "registro diferido".
- **Retención configurable.** Mínimo: último año más un año tras la baja. Purga controlada después, alineada con la LFPDPPP.
- **Exportación para inspección** en **PDF y JSON o CSV** (7ª fr. V), con RFC o registro patronal, CURP y puesto (4ª). Conviene un hash de integridad.
- **Acuerdo para prueba plena.** Las disposiciones obligan a adecuar los contratos (11ª). El producto puede generar la cláusula y recabar la aceptación electrónica del trabajador, más la confirmación periódica de registros.

---

## 7. Preguntas abiertas
1. ~~¿Qué empresas o sectores quedarán exceptuados?~~ Respondida (4.1, 15 supuestos). **Nueva duda:** ¿el umbral de microempresa se mide por centro de trabajo o por empresa?
2. ~~¿Qué medios electrónicos serán válidos?~~ Neutralidad tecnológica con elementos mínimos (7ª). Una hoja de cálculo editable no cumple la inalterabilidad ni la trazabilidad. No se exige sello de tiempo.
3. ~~¿Cuánto tiempo hay que conservar los registros?~~ Último año y un año después de extinguida la relación (4.1).
4. ¿Cómo se acredita el "acuerdo" para la prueba plena? **Sigue abierta.** Las disposiciones no lo dicen; la vía probable es la adecuación de contratos (11ª fr. I).
5. ~~¿Habrá una plataforma de la STPS?~~ No: la entrega es a requerimiento, en PDF y JSON o CSV (3ª y 7ª).
6. ¿Cómo aplica al trabajo en plataformas digitales y al teletrabajo (art. 330-A y ss.)?

---

## 8. Fuentes oficiales consultadas

**Diario Oficial de la Federación**
- [Decreto reforma LFT, reducción de jornada. DOF 01/05/2026 (nota 5786537)](https://www.diariooficial.gob.mx/nota_detalle.php?codigo=5786537&fecha=01%2F05%2F2026) · [versión popup](https://dof.gob.mx/nota_detalle_popup.php?codigo=5786537)
- [Decreto reforma art. 123 constitucional. DOF 03/03/2026 (nota 5781417)](https://dof.gob.mx/nota_detalle.php?codigo=5781417&fecha=03%2F03%2F2026) · [PDF edición vespertina](https://dof.gob.mx/2026/PRESREP/RCRJL_03032026_VES.pdf) · [SIDOF](https://sidof.segob.gob.mx/notas/5781417)
- [Acuerdo STPS de simplificación de trámites. DOF 17/07/2026 (nota 5793865)](https://www.dof.gob.mx/nota_detalle.php?codigo=5793865&fecha=17%2F07%2F2026) (no regula el registro)

- Transcripción en este repositorio: [fuentes/dof-2026-12-16-disposiciones-registro-jornada.md](fuentes/dof-2026-12-16-disposiciones-registro-jornada.md) · [DOF, nota completa](https://www.dof.gob.mx/nota_detalle.php?codigo=5807804&fecha=16/12/2026)
- [Disposiciones de carácter general que determinan el ámbito de aplicación y excepción del Registro Electrónico de la Jornada Laboral. DOF 16/12/2026 (SIDOF 5807804)](https://sidof.segob.gob.mx/notas/docFuente/5807804) · [ficha SIDOF](https://sidof.segob.gob.mx/notas/5807804) · [DOF popup](https://dof.gob.mx/nota_detalle_popup.php?codigo=5807804)

**Cámara de Diputados**
- [Reforma 52 LFT, PDF del DOF 01-05-2026](https://www.diputados.gob.mx/LeyesBiblio/ref/lft/LFT_ref52_01may26.pdf)
- [Índice de reformas a la LFT](https://www.diputados.gob.mx/LeyesBiblio/ref/lft.htm) · [LFT texto vigente](http://www.diputados.gob.mx/LeyesBiblio/pdf/LFT.pdf)
- [Minuta del Senado enviada a Diputados (08/04/2026)](https://www.diputados.gob.mx/LeyesBiblio/senclave/66/CS-LXVI-II-2P-63/01_minuta_a2_63_08abr26.pdf)
- [Gaceta Parlamentaria, 9 abr 2026](https://gaceta.diputados.gob.mx/Gaceta/66/2026/abr/20260409-I.html)
- [Boletín: aprobación por unanimidad](https://comunicacionsocial.diputados.gob.mx/index.php/boletines/-por-unanimidad-la-camara-de-diputados-aprobo-reducir-la-jornada-laboral-de-48-a-40-horas-semanales-sin-disminucion-salarial-y-de-manera-gradual)
- [Nota: publica el DOF la reforma LFT](https://comunicacionsocial.diputados.gob.mx/index.php/notilegis/publica-dof-reforma-para-reducir-jornada-laboral-de-48-a-40-horas-semanales-sin-disminucion-salarial-y-de-manera-gradual)
- [Nota: publica el DOF la reforma al art. 123](https://comunicacionsocial.diputados.gob.mx/index.php/notas/publica-dof-reforma-al-articulo-123-de-la-constitucion-politica-en-materia-de-reduccion-de-la-jornada-laboral)
- [Minuta reforma constitucional (24/02/2026)](https://www.diputados.gob.mx/LeyesBiblio/votos/20260224_jornada/01_minuta_jornada_24feb26.pdf)

**Senado de la República**
- [Dictamen de Comisiones Unidas, reducción de jornada (08/04/2026)](https://infosen.senado.gob.mx/sgsp/gaceta/66/2/2026-04-08-2/assets/documentos/Dictamen_Reducci%C3%B3n_Jornada_Laboral_Act-08042026.pdf)
- [Comunicado: aprueba el Pleno la reforma LFT](https://comunicacionsocial.senado.gob.mx/informacion/comunicados/14915-aprueba-pleno-del-senado-reforma-a-ley-federal-del-trabajo-para-reducir-la-jornada-laboral-a-40-horas-semanales)
- [Comunicado: avance en comisiones](https://comunicacionsocial.senado.gob.mx/informacion/comunicados/14899-avanzan-en-comisiones-del-senado-reformas-a-ley-federal-del-trabajo-para-reducir-la-jornada-laboral)
- [Comunicado: declaratoria de la reforma constitucional](https://comunicacionsocial.senado.gob.mx/informacion/comunicados/14502-senado-emite-declaratoria-de-aprobacion-de-la-reforma-constitucional-que-reduce-la-jornada-laboral)
- [Dictamen de la reforma constitucional (11/02/2026)](https://infosen.senado.gob.mx/sgsp/gaceta/66/2/2026-02-10-1/assets/documentos/Dictamen_Jornada_Laboral_11022026.pdf)

**Ejecutivo Federal / STPS**
- [STPS: Establece Secretaría del Trabajo disposiciones para implementar el Registro Electrónico de la Jornada Laboral (boletín 136/2026)](https://www.gob.mx/stps/prensa/establece-secretaria-del-trabajo-disposiciones-para-implementar-el-registro-electronico-de-la-jornada-laboral)
- [STPS: Reducción de la jornada laboral a 40 horas, preguntas frecuentes](https://www.gob.mx/stps/documentos/reduccion-de-la-jornada-laboral-a-40-horas-preguntas-frecuentes?state=published)
- [STPS: presenta proyecto de reforma de 40 horas](https://www.gob.mx/stps/prensa/secretaria-del-trabajo-presenta-proyecto-de-reforma-para-semana-laboral-de-40-horas-en-beneficio-de-13-4-millones-de-trabajadores?idiom=es-MX)
- [Presidencia: anuncio del proyecto de reforma](https://www.gob.mx/presidencia/prensa/presidenta-claudia-sheinbaum-anuncia-proyecto-de-reforma-para-la-implementacion-gradual-de-la-jornada-laboral-de-40-horas)
- [Sistema de Información Legislativo (Segob): minuta](http://sil.gobernacion.gob.mx/Archivos/Documentos/2026/04/asun_5063096_20260408_1775769174.pdf) · [dictamen](http://sil.gobernacion.gob.mx/Archivos/Documentos/2026/04/asun_5062610_20260408_1775673369.pdf) · [iniciativa del 22/09/2026, art. 132](http://sil.gobernacion.gob.mx/Archivos/Documentos/2026/09/asun_5138764_20260922_1790200982.pdf)

**Gobierno estatal (contexto, no federal)**
- [Puerto Interior, Gobierno de Guanajuato: ¿Qué empresas estarán exceptuadas del registro electrónico de jornada laboral? (20/12/2026)](https://puertointerior.guanajuato.gob.mx/blog/2026/12/20/que-empresas-estaran-exceptuadas-del-registro-electronico-de-jornada-laboral/)
- [Puerto Interior, Gobierno de Guanajuato: ¿En qué países es exigible el reloj checador?](https://puertointerior.guanajuato.gob.mx/blog/2026/04/16/en-que-paises-es-exigible-el-reloj-checador-nueva-obligacion-patronal-que-avanza-en-mexico/)
