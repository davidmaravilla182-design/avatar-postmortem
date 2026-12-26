# Características del MVP

> Borrador v0.4, 26 de diciembre de 2026. **Todavía no se construye.**
> Se basa en los [requisitos](requisitos-producto.md), los [competidores](competidores.md) y las [disposiciones del DOF](fuentes/dof-2026-12-16-disposiciones-registro-jornada.md). Si hay diferencia de alcance con los requisitos, manda este documento.
> Se toman ideas de funciones comunes en el mercado, no el diseño, los textos ni el código de nadie.

## Qué es, en una frase

Un registro de jornada para constructoras que **sigue al trabajador entre obras, funciona sin señal e incluye a la gente de los subcontratistas**.

## Qué se toma de cada competidor

| Ventaja observada | Quién la anuncia | Decisión |
|---|---|---|
| El encargado registra a la cuadrilla con su celular | Obra Clock, Journix, Checador.mx | **MVP** |
| Foto de evidencia al checar | Obra Clock | **MVP**, sin reconocimiento facial |
| Uso sin señal | Journix, Checador.mx, Obra Clock, NeoCheck, Worky | **MVP** |
| Checada ligada a la obra y ubicación | Journix, NeoCheck, WhatsTime | **MVP** |
| Horas y costo por obra | CANTERA, Worky, Obra Clock | **MVP**, versión sencilla |
| Bitácora inalterable con hash | Journix, Chekko, Checador.mx | **MVP** |
| Aceptación del trabajador | Journix | **MVP** |
| Reporte verificable por persona y periodo | Chekko | **MVP**, en PDF, CSV y JSON |
| QR y PIN | Chekko | **MVP**, con QR personal |
| El contratista no paga | Twind | **MVP** |
| Prueba gratis | Checador.mx, Journix | **Piloto**, limitada a una obra |
| Exportación a nómina (CONTPAQi, NOI) | Journix | Después; el MVP entrega un CSV |
| Validación de IMSS y REPSE | Twind, Verifty | Después |
| Sello NOM-151 | Worky | Después |
| Presupuesto y nómina completa | CANTERA, Worky | **No**: es otro producto |
| Reconocimiento facial y NFC | Checador.mx, CANTERA | **No** por ahora: datos sensibles o equipo extra |
| Checar por WhatsApp | WhatsTime | **No**: requiere que cada trabajador tenga celular y señal |
| Usuarios ilimitados gratis | Jibble | **No**: costo de soporte sin ingreso |

**Diferenciador:** la jornada de los subcontratistas en el mismo sistema, con una identidad por trabajador que sirve en cualquier obra. No se encontró en ningún competidor. **Falta validar que alguien lo necesite y pueda exigirlo.**

## Prioridad: que sea simple

La pantalla con la que abre el dueño responde una sola pregunta: **¿cuántas personas registradas en cada obra faltaron hoy y el encargado ya anotó el motivo?** Horas, costos y reportes quedan un paso atrás. El encargado solo hace dos cosas: registrar a quien llega y anotar por qué faltó alguien.

## Usuarios

| Rol | Qué hace | Dónde |
|---|---|---|
| Administrador de la constructora | Obras, trabajadores, subcontratistas y reportes | Web |
| Encargado de obra | Registra entradas y salidas | Celular Android |
| Trabajador | Checa con QR y PIN; consulta, acepta y pide aclaraciones | Celular del encargado o liga personal |
| Oficina: contador, abogado o recursos humanos | Completa lo que falte y exporta el reporte para la autoridad | Web |
| Subcontratista | Da de alta a su gente y ve sus propios registros | Web, sin costo |

## Funciones

### 0. Faltas y consulta (lo principal)
- F31. Cada trabajador tiene una obra asignada y cada obra una hora límite de llegada, que define la empresa. Antes de esa hora aparece «por llegar»; después, «faltó».
- F32. El dueño ve por obra: cuántos faltaron de cuántos registrados, quiénes son y el motivo, o «Sin motivo».
- F33. El encargado anota el motivo con un toque: permiso, motivo de salud, vacaciones, incapacidad, no avisó u otro. No se piden diagnósticos. Queda quién lo anotó y a qué hora; si se cambia, el anterior se conserva.
- F34. Quien se registra en otra obra no cuenta como falta.
- F35. Consulta por persona, obra y día, con filtro de solo faltas.
- F36. Si una obra está sin señal, se avisa que sus datos pueden no estar al día.
- F37. **Aviso diario al dueño**, a la hora que elija: cuántos faltaron por obra y cuántos siguen sin motivo. Al tocarlo se abre la lista.
- F38. El aviso no lleva nombres ni motivos, porque puede verse en la pantalla bloqueada.
- F39. Si una obra no ha enviado datos, el aviso lo dice («Nave Poniente: sin datos desde las 7:40») y no da sus faltas por ciertas.
- F40. El aviso se puede apagar y se elige si llega también cuando no faltó nadie. Uno por día; los motivos que se anoten después se ven en la app.

Canal del aviso, por definir: notificación de la app o correo para empezar. WhatsApp requiere una cuenta de empresa y cobra por mensaje; se agregaría si los clientes lo piden.

Por definir: hora límite por obra, días de descanso de cada trabajador y si las faltas del personal de subcontratistas cuentan en el mismo total.

### 1. Altas
- F1. Empresa con razón social y RFC o registro patronal.
- F2. Obras con nombre, ubicación y encargados.
- F3. Trabajadores con nombre, CURP, puesto, patrón y si están obligados o exceptuados. Carga individual o por archivo.
- F4. QR personal digital, con opción de imprimir. La impresión la paga el cliente.
- F5. Reposición de QR y PIN; el QR anterior se cancela.

### 2. Checar en obra
- F6. El encargado elige la obra, escanea el QR, el trabajador escribe su PIN y se toma una foto. **La hora la pone el sistema.**
- F7. Entrada, salida e inicio y fin de descanso.
- F8. Si alguien olvida su QR, se busca por nombre y se registra con PIN y foto. Queda marcado.
- F9. Cualquier trabajador vigente puede checar en cualquier obra autorizada, aunque no estuviera en la lista del día.
- F10. **Cambio de obra:** checar en otra obra cierra el tramo anterior y abre uno nuevo. El traslado queda señalado para revisión.
- F11. Ubicación solo al momento de checar, nunca continua.

### 3. Sin señal
- F12. El celular guarda los registros cifrados y los envía al volver la señal, con su hora original.
- F13. Se registra la diferencia entre la hora del celular y la del servidor; si es anormal, se marca.
- F14. Si dos celulares sin señal generan registros que chocan, **no se borra ninguno**: se crea una incidencia.
- F15. El encargado ve cuántos registros faltan por enviar.

### 4. Cálculo
- F16. Horas ordinarias y extraordinarias por día y semana, con los topes de cada año.
- F17. **Las horas de varias obras se suman si el patrón es el mismo.** Con patrones distintos, no.
- F18. Avisos antes de rebasar los topes.
- F19. Horas por obra y costo estimado, con el costo por hora que capture la empresa. No es cálculo de nómina.

### 5. Evidencia para el DOF
- F20. Nada se borra ni se edita: cada corrección es un registro nuevo con autor, fecha y motivo. Los registros llevan hash encadenado.
- F21. Incidencias: olvido, falla, falta justificada, vacaciones, incapacidad y comisión.
- F22. Liga personal para que el trabajador vea sus registros y pida aclaraciones. Se indica si está dentro de los 15 días; fuera de plazo se recibe, marcada como tal.
- F23. Aceptación semanal del trabajador, o inconformidad.
- F24. Constancia de aviso de privacidad, cláusula aceptada y capacitación.
- F25. Reporte por trabajador y periodo en **PDF, CSV y JSON**, con todos los datos que pide la disposición 4ª.
  - Patrón: nombre o razón social, y RFC o registro patronal.
  - Trabajador: nombre, CURP, y puesto o categoría.
  - Por jornada: fecha, inicio, fin, horas ordinarias, horas extra, incidencias y, en su caso, descansos.
  - Quién lo emitió y cuándo, para la autenticidad que pide la disposición 9ª.
- F26. Conservación: último año y un año después de la baja, como mínimo.

- F41. **Pantalla de oficina:** elegir trabajador o todos, elegir periodo, revisar y exportar.
- F42. **Revisión antes de exportar:** lista lo que falta (CURP, puesto, salida sin registrar, falta sin motivo) con un botón para resolverlo ahí mismo.
- F43. **Se puede exportar con pendientes.** Salen marcados; el sistema nunca rellena ni inventa datos.
- F44. Toda corrección de la oficina deja el dato original, quién la hizo, cuándo y por qué.
- F45. Acceso propio para el contador o abogado externo, que la empresa puede quitar. Es de los pocos roles que ven la CURP; el encargado no la ve. Queda registro de cada exportación.
- F46. Recordatorio de lo que no resuelve el reporte: contratos adaptados, capacitación y conservación de registros.
- F47. Cada patrón exporta solo a su propia gente.

Por validar con un abogado: si las faltas deben ir en el reporte o basta con las incidencias justificadas, y si se entrega un renglón por jornada o uno por tramo de obra. La disposición no fija un diseño.

### 6. Subcontratistas
- F27. La constructora invita a un subcontratista a una obra; este da de alta a su gente sin costo.
- F28. Cada patrón es dueño de sus registros y genera sus propios reportes.
- F29. La constructora ve quién está en su obra y sus horas ahí. **No ve** CURP, sueldo, costos ni otras obras del subcontratista.
- F30. Lista de quién está en la obra en este momento, propios y subcontratados.

## Fuera del MVP

Nómina, conexión con IMSS o REPSE, NOM-151, reconocimiento facial, NFC, WhatsApp, iPhone para encargados, módulo de aguacate y venta automática en línea. Las primeras ventas serían por videollamada.

## Pruebas que debe pasar

1. Un trabajador va de la obra A a la B el mismo día, sin señal, y termina con horas extra: las horas se suman y se reparten bien por obra.
2. Dos encargados sin señal registran a la misma persona: no se pierde nada y aparece una incidencia.
3. Se cambia la hora del celular: queda marcado.
4. Se corrige un registro: el original sigue visible y se sabe quién corrigió.
5. Alguien intenta editar la base directamente: la verificación del hash lo detecta.
6. Un trabajador de subcontratista checa en obra: su patrón ve todo; la constructora solo lo permitido.
7. El reporte se compara contra la disposición 4ª sin que falte ningún dato.
8. Una cuadrilla de 30 personas entra en menos de 10 minutos *(meta por confirmar en obra)*.
9. El dueño sabe cuántos faltaron y cuántos no tienen motivo en menos de 10 segundos, sin ayuda *(meta por confirmar)*.
10. Una falta anotada sin señal llega después con su hora original.
11. El aviso llega a la hora elegida, una sola vez, y advierte si falta información de una obra.
12. La oficina exporta una semana sin ayuda, y un contador o abogado laboral confirma que el archivo sirve para una inspección.

## Piloto

Dos obras del contacto entre las que se mueva gente y, si se puede, un subcontratista. **Dos semanas en paralelo con su registro actual**, sin sustituirlo.

Éxito *(metas iniciales, por ajustar)*:
- al menos 95 % de las entradas y salidas quedan registradas;
- las horas coinciden con su registro, o la diferencia se explica;
- la constructora acepta pagar al terminar.

## Condiciones antes de construir

- [ ] El dueño confirma que el cambio de obra le cuesta tiempo o dinero.
- [ ] Puede exigir el registro a sus subcontratistas. **Si no, se quita la sección 6 y desaparece el diferenciador.**
- [ ] Se probó Journix con la prueba 1 y se sabe qué le falta.
- [ ] Un abogado revisó la aceptación, el aviso de privacidad y el uso de la foto.

## Riesgos

- **QR y PIN se pueden prestar.** La foto ayuda a detectarlo, no lo impide.
- **Verificar el PIN sin señal** obliga a guardar datos en el celular; un teléfono perdido debe poder bloquearse y no exponer CURP.
- **El encargado concentra el registro.** Todo queda a su nombre y el trabajador puede inconformarse.
- **Competidores:** CANTERA, Twind o Journix podrían agregar la función de subcontratistas.
