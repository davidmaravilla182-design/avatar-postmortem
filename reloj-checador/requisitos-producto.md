# Reloj checador para empresas: requisitos del producto (v0.1)

> Fecha: 25 de diciembre de 2026. Borrador inicial.
> Base regulatoria: [investigacion-regulatoria.md](investigacion-regulatoria.md), en especial la sección 4.1 sobre las disposiciones de la STPS del DOF 16/12/2026.
> **Advertencia:** las disposiciones se conocen por extractos, no por su texto íntegro. Cada requisito marcado **[DOF]** debe cotejarse con el texto completo antes de construirlo.

Convención de etiquetas:
- **[LFT]** viene de la Ley Federal del Trabajo.
- **[DOF]** viene de las disposiciones de la STPS (16/12/2026).
- **[DP]** viene de la ley de datos personales para particulares (LFPDPPP 2025).
- **[NOM-151]** viene de la norma de conservación de mensajes de datos.
- **[Producto]** es una decisión de diseño propia, no una obligación.

---

## 1. Decisiones tomadas y supuestos

| Tema | Decisión | Estado |
|---|---|---|
| Cliente | **Empresas privadas** (apartado A de la LFT) | Confirmado por David (25/12/2026) |
| Tamaño inicial | **Grandes empresas (251 o más)**: son las primeras obligadas, desde el 01/05/2027. Después medianas (2029) y pequeñas (2030) | Supuesto; confirmar |
| Forma de checar | App móvil y navegador web; tableta en modo kiosco como opción. **Sin biometría en la primera versión** | Supuesto; confirmar |
| Alcance | Registro, cálculo de horas ordinarias y extra, y exportación a nómina | Supuesto; confirmar |
| Modelo | Software como servicio (en línea) con funcionamiento sin conexión | Supuesto |

---

## 2. Requisitos regulatorios (obligatorios)

### 2.1 Qué se registra
- R1 [LFT art. 132 XXXIV] Hora de **inicio y fin** de la jornada de **cada persona trabajadora**.
- R2 [DOF] Horas **ordinarias y extraordinarias**, **incidencias** y, cuando aplique, **periodos de descanso**.
- R3 [Producto] Cada evento guarda:
  - el trabajador;
  - el tipo de evento;
  - la fecha y hora del servidor y la del dispositivo;
  - el origen (app, web o kiosco);
  - si fue un registro diferido (capturado sin conexión).

### 2.2 Integridad
- R4 [DOF] **Inalterabilidad.** Nadie, ni siquiera el administrador, puede borrar o editar un registro. La base de datos es de solo agregar (append-only).
- R5 [DOF] **Trazabilidad.** Toda corrección se guarda como un evento nuevo, con autor, fecha, motivo y referencia al registro original. El registro original nunca se modifica.
- R6 [DOF] **Autenticidad.** Cada registro identifica a quien lo generó: el trabajador autenticado o el administrador que corrige.
- R7 [Producto] **Cadena de hashes**: cada evento incluye el hash del anterior. Se publica un sello de tiempo diario sobre el último hash (ver 2.6).

### 2.3 Fallas y modo sin conexión
- R8 [DOF] **Registro alternativo** cuando falle la conectividad o la energía. La app guarda el evento localmente y lo sincroniza después.
- R9 [DOF] Al sincronizar se **conserva la fecha y hora original** y el evento queda marcado como diferido.
- R10 [DOF] **Respaldos** periódicos, cifrados y en otra ubicación.
- R11 [Producto] Para evitar relojes manipulados en el teléfono:
  - registrar la diferencia entre la hora del dispositivo y la del servidor en cada sincronización;
  - alertar si es anormal.

### 2.4 Derechos del trabajador
- R12 [DOF] **Consulta** de sus propios registros en cualquier momento.
- R13 [DOF] **Solicitud de corrección** con un plazo de **15 días**. Hay que confirmar en el DOF desde cuándo se cuenta. El flujo es: solicitud → respuesta de la empresa → resultado, todo trazable.

### 2.5 Conservación y entrega a la autoridad
- R14 [DOF] Conservar los registros **durante el último año y un año después de que termine la relación laboral**. La retención se calcula por trabajador a partir de su fecha de baja.
- R15 [DP] Al vencer la retención, **bloqueo y supresión** controlados, con constancia de la supresión.
- R16 [LFT/DOF] **Exportación para inspección**, cuando la autoridad la pida: documento electrónico con los datos de identificación de la empresa y del trabajador más el registro, por periodo y por trabajador.
- R17 [Producto] No existe un formato oficial publicado (pendiente confirmar en el DOF). Se ofrece:
  - PDF firmado para lectura;
  - CSV o XML para análisis;
  - un archivo de verificación con los hashes y el sello de tiempo.

### 2.6 Valor probatorio
- R18 [LFT art. 132 XXXIV] El registro hace **prueba plena si se acredita que fue acordado** entre trabajador y empresa. **Pendiente**: cómo se acredita según el DOF. Mientras tanto:
  - **Aceptación electrónica** de la política de registro al dar de alta al trabajador, con firma electrónica y constancia.
  - **Confirmación periódica** (semanal o quincenal) de sus registros por el trabajador, o señalamiento de inconformidad.
  - Una cláusula modelo para el contrato o el reglamento interior de trabajo, que la empresa revisará con su abogado.
- R19 [NOM-151] Opcional, recomendado: **constancia NOM-151** de un prestador de servicios de certificación acreditado por la Secretaría de Economía.
  - Se envía solo el **hash** (SHA-256), no los datos del trabajador. Se obtiene un sello digital de tiempo (RFC 3161) que prueba que el registro existía en esa fecha y no se ha alterado.
  - Se puede sellar un resumen diario, no cada evento, para bajar el costo.
  - Ni la LFT ni el DOF exigen este sello (según lo leído hasta ahora). Su valor es reforzar la prueba en un juicio.

### 2.7 Quién está obligado
- R20 [DOF] Clasificar a cada trabajador como **obligado** o **exceptuado**, con el motivo: microempresa, trabajo especial o puesto directivo con autonomía sobre su tiempo.
- R21 [DOF] Los exceptuados pueden registrarse voluntariamente. La excepción **no** elimina los topes de jornada ni el pago de horas extra, así que el sistema los sigue calculando si se usa.
- R22 [Producto] Fecha de obligatoriedad según el tamaño de la empresa (calendario escalonado), para avisar a cada cliente cuándo le toca.

---

## 3. Reglas de jornada (motor de cálculo)

- R23 [LFT] Tope semanal de jornada ordinaria por año:

  | Año | Tope semanal |
  |---|---|
  | 2026 | 48 h |
  | 2027 | 46 h |
  | 2028 | 44 h |
  | 2029 | 42 h |
  | 2030 | 40 h |

  Las reglas se versionan por fecha de vigencia.
- R24 [LFT] Horas extra:
  - tope semanal de 9 / 9 / 10 / 11 / 12 h, según el año;
  - pago al **100 %**;
  - el excedente, hasta 4 h semanales, al **200 %**;
  - máximo **12 h diarias** sumando jornada y horas extra.
- R25 [LFT] Jornada diurna, nocturna y mixta; distribución pactada (art. 58); descansos.
- R26 [Producto] **Alertas** antes de rebasar topes, para el supervisor y para recursos humanos.
- R27 [Producto] Exportación a nómina en CSV configurable. Conectores con sistemas de nómina comunes en una fase posterior.

---

## 4. Datos personales [DP]

- R28 Aviso de privacidad para trabajadores. El registro de jornada es una **obligación legal**, lo que permite tratar esos datos sin consentimiento (LFPDPPP). Hay que verificar el artículo exacto en la ley vigente, porque la numeración cambió en 2025.
- R29 **Ubicación:** solo al checar, nunca rastreo continuo. Debe poder desactivarse por empresa. Se informa en el aviso de privacidad.
- R30 **Biometría:** fuera de la primera versión. Si se agrega:
  - consentimiento **expreso y por escrito** (art. 8 de la LFPDPPP 2025 para datos sensibles; confirmar si la biometría de identificación se considera dato sensible);
  - siempre una **alternativa no biométrica**.
- R31 Cifrado en tránsito y en reposo, control de acceso por rol y bitácora de accesos.
- R32 La empresa cliente es **responsable** de los datos y el proveedor es **encargado**. Se firma un contrato de encargo de tratamiento con cada cliente.

---

## 5. Roles

| Rol | Puede |
|---|---|
| Trabajador | Checar, ver sus registros, pedir correcciones, confirmar periodos |
| Supervisor | Ver a su equipo, aprobar o rechazar correcciones y horas extra |
| Recursos humanos | Administrar trabajadores, excepciones, horarios, reportes y exportaciones |
| Auditor / inspección | Solo lectura y exportaciones, con bitácora de accesos |
| Soporte del proveedor | Sin acceso a datos personales salvo autorización registrada |

---

## 6. Primera versión (MVP) propuesta

Incluye:
- Checar desde el móvil (con modo sin conexión) y desde la web.
- Bitácora inalterable con cadena de hashes.
- Portal del trabajador con consulta y corrección.
- Clasificación de obligados y exceptuados.
- Motor de jornada y horas extra.
- Reportes y exportación para inspección y para nómina.
- Retención automática.
- Aceptación electrónica de la política de registro.

Fuera de la primera versión:
- Biometría.
- Kiosco con hardware propio.
- Constancia NOM-151 (fase 2).
- Conectores directos con sistemas de nómina.
- Multipaís.

**Fecha objetivo:** tener el MVP operando con clientes piloto **antes del 1 de mayo de 2027**, cuando empieza la obligación para grandes empresas.

---

## 7. Pendientes

1. **Leer el texto íntegro del DOF** (SIDOF 5807804) para confirmar:
   - la lista de excepciones;
   - el calendario escalonado;
   - el plazo de corrección;
   - el formato de entrega;
   - cómo se acredita el "acuerdo".
2. Confirmar con David los supuestos de la sección 1.
3. Opinión de un abogado laboralista sobre R18: cláusula y mecanismo de aceptación.
4. Elegir un prestador NOM-151 acreditado y cotizar el costo por sello (fase 2).
5. Confirmar en la LFPDPPP vigente el artículo de la excepción por obligación legal y el tratamiento de la biometría.

---

## Fuentes oficiales (adicionales a las de la investigación)

- [NOM-151-SCFI-2016, Requisitos para la conservación de mensajes de datos y digitalización de documentos (DOF 30/03/2017)](https://www.gob.mx/cms/uploads/attachment/file/483868/Norma_Oficial_Mexicana_NOM-151-SCFI-2016_Requisitos_que_deben_observarse_para_la_conservacion_de_mensajes_de_datos_y_digitalizacion_de_documentos.pdf)
- [Secretaría de Economía: marco jurídico de los Prestadores de Servicios de Certificación](https://psc.economia.gob.mx/marco_juridico.html)
- [LFPDPPP vigente, Cámara de Diputados](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf)
- [Disposiciones STPS del Registro Electrónico de la Jornada Laboral, DOF 16/12/2026](https://sidof.segob.gob.mx/notas/docFuente/5807804)
