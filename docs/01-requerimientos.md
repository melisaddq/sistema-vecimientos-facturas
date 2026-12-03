# Requerimientos

## 1. Introducción

**Propósito.** El sistema centraliza los vencimientos de pagos de una organización (facturas de servicios, impuestos, proveedores, cuotas y gastos varios), avisa con anticipación qué hay que pagar y registra cómo se pagó.

**Problema.** Hoy el seguimiento se hace en un Excel revisado a mano todos los días. Las facturas se descargan una por una con su código identificador, los montos y fechas se tipean, y no hay avisos: depende de la memoria de quien lo lleva (por ejemplo, recordar que un impuesto ya se pagó en forma anual).

**Alcance general.** Aplicación web para cualquier organización (empresa o persona individual), cada una con sus propios datos. Carga de comprobantes por foto, PDF o manual; vencimientos recurrentes; registro de pagos por medio de pago; tableros; recordatorios por mail.

**Glosario**

| Término | Significado |
| --- | --- |
| Organización | Empresa o persona que usa el sistema. Sus datos están aislados de las demás. |
| Obligación | Ficha de algo que se paga, cargada una vez: servicio, impuesto, proveedor, cuota. Tiene un código identificador único. |
| Vencimiento | Cada aparición concreta de una obligación, con fecha y monto. Puede tener 2do vencimiento. |
| Pago | Salida de dinero real: fecha, monto, moneda y medio de pago. Un vencimiento puede tener varios pagos y un pago puede cubrir varios vencimientos. |
| Comprobante | Factura, remito o similar, en foto o PDF, del que se extraen los datos. |
| Medio de pago | Efectivo, transferencia, depósito, débito automático u otro que defina la organización. |
| Día hábil | Día que no es sábado, domingo ni feriado. |

## 2. Proceso actual (as-is)

Una persona lleva todos los vencimientos en una planilla de Excel y la revisa a diario.

1. **Inicio de mes:** descarga las facturas de cada sitio (proveedores de servicios, organismos) usando el código identificador de cada una, guardado en el Excel.
2. **Cada semana:** revisa qué facturas ya están disponibles, porque no todas se emiten a principio de mes y algunas se emiten cada dos o más meses.
3. **Carga:** completa a mano monto y fecha de vencimiento. Algunos gastos no tienen factura ni remito.
4. **Seguimiento diario:** mira en el Excel qué vence ese día y decide cómo pagarlo.

**Tipos de vencimiento observados**

- **Fecha fija recurrente:** impuestos municipales o provinciales, por ejemplo el día 10 de cada mes o el siguiente día hábil.
- **Fecha variable recurrente:** teléfono, internet. Llegan con regularidad, pero fecha y monto cambian.
- **Periodicidad no mensual:** bimestral, trimestral, semestral, anual.
- **Con opción de pago anual:** por ejemplo ARBA, 6 cuotas al año; en la primera (febrero) permite pagar el año completo.
- **Con 2do vencimiento:** se intenta pagar en el primero; si no, queda el segundo con su monto con recargo.
- **Únicos o en cuotas:** proveedores y otros gastos.

**Dolores principales:** recordar qué está pendiente de emitir, recordar pagos anuales ya hechos, no tener avisos, no ver cuánto sale por día y por qué medio.

## 3. Actores y roles

Hay dos roles dentro de cada organización. Los dos pueden cargar y editar obligaciones, vencimientos y pagos.

| Rol | Quién suele ser | Puede |
| --- | --- | --- |
| Operador | Quien carga y paga | Cargar y editar todo lo operativo. Ver el tablero diario y el tablero de pagos del mes en curso. Ver el mes anterior solo si el administrador lo habilita. |
| Administrador | Dueño, jefe, responsable de gastos | Todo lo del operador. Gestionar usuarios. Ver el tablero de pagos de meses anteriores e historial. Habilitar o deshabilitar al operador el acceso al mes anterior. Configurar alertas, medios de pago y destinatarios de mail. |

**Actores externos:** el servidor de mail (envía el resumen diario) y el servicio de lectura de comprobantes (extrae datos de fotos y PDF).

## 4. Modelo conceptual y estados

El modelo separa tres conceptos que en el Excel estaban en una sola fila: la **obligación** (se carga una vez), el **vencimiento** (cada aparición) y el **pago** (la salida de dinero real). Esa separación resuelve pagos parciales, pagos anuales y el tablero por medio de pago.

| Entidad | Datos principales | Relación |
| --- | --- | --- |
| Organización | Nombre, configuración, medios de pago, destinatarios de mail | Tiene usuarios y obligaciones |
| Usuario | Nombre, mail, rol | Pertenece a una organización |
| Obligación | Nombre, proveedor u organismo, código identificador único, tipo, periodicidad, regla de fecha, monto pactado (opcional), moneda, medio de pago habitual, cantidad de cuotas (si aplica) | Genera vencimientos |
| Vencimiento | Período o número de cuota, fecha y monto del 1er vencimiento, fecha y monto del 2do (opcionales), estado, saldo pendiente | Pertenece a una obligación; tiene pagos, recordatorios y comprobantes |
| Pago | Fecha, monto, moneda, medio de pago | Cubre uno o varios vencimientos |
| Recordatorio | Fecha, origen (automático o "recordarme tal día") | Pertenece a un vencimiento |
| Comprobante | Archivo (foto o PDF), datos extraídos, estado de lectura | Se asocia a un vencimiento |
| Feriado | Fecha, descripción | Se usa para calcular días hábiles |

**Regla de fecha** de una obligación: día fijo del mes con corrimiento al siguiente día hábil, o fecha variable (se completa con cada factura).

**Estados de un vencimiento**

```mermaid
stateDiagram-v2
    state "Pagado parcial" as PagadoParcial
    state "Impago con 2do vto." as ImpagoCon2do
    state "Vencido impago" as VencidoImpago
    [*] --> Incompleto
    [*] --> Pendiente
    Incompleto --> Pendiente: completa monto y fecha
    Pendiente --> PagadoParcial: pago parcial
    PagadoParcial --> Pagado: salda
    Pendiente --> Pagado: pago total
    Pendiente --> ImpagoCon2do: vence el 1ro, hay 2do
    ImpagoCon2do --> Pendiente: pagar en 2do, con monto
    ImpagoCon2do --> Incompleto: pagar en 2do, sin monto
    ImpagoCon2do --> VencidoImpago: vence el 2do
    Pendiente --> VencidoImpago: vence el último vto.
    VencidoImpago --> PagadoParcial: pago parcial
    VencidoImpago --> Pagado: pago total
```

Lo que vence sin pagar queda en rojo hasta que el usuario decide: si tiene 2do vencimiento, lo marca para pagar en esa fecha; si no, elige cuándo pagarlo. Desde cualquier estado impago o pendiente se puede registrar un pago. En V2 se suma el estado Cubierto, para vencimientos saldados por un pago anual.

## 5. Requerimientos funcionales

Cada requerimiento indica en qué versión entra (V1 = primera versión, V2 = segunda).

**Obligaciones**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-01 | Alta, edición y baja de obligaciones con código identificador único dentro de la organización. | V1 |
| RF-02 | Periodicidades: única, mensual, bimestral, trimestral, semestral, anual y en N cuotas. | V1 |
| RF-03 | Regla de fecha fija (ej.: día 10) con corrimiento al siguiente día hábil según feriados. | V1 |
| RF-04 | Monto pactado opcional; si existe, se aplica a los vencimientos generados. | V1 |
| RF-05 | Buscar una obligación por su código y reutilizar sus datos al cargar un vencimiento nuevo. | V1 |

**Vencimientos**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-06 | Generar automáticamente los vencimientos futuros de cada obligación recurrente. | V1 |
| RF-07 | Permitir vencimientos con monto o fecha en blanco (estado Incompleto). | V1 |
| RF-08 | Registrar 2do vencimiento con fecha y monto propios. Si no se pagó al 1ro, queda "Impago · tiene 2do vto." (rojo) hasta que el usuario marca pagarlo en el 2do: con monto cargado pasa a Pendiente; sin monto, a Incompleto con aviso de monto faltante. | V1 |
| RF-09 | Cuotas: cargar todas al inicio, o dejar montos en blanco y completarlos después. | V1 |
| RF-10 | Vencido sin pagar y sin 2do vencimiento: queda pendiente y el usuario elige cuándo recordarlo. | V1 |
| RF-11 | Carga manual de un vencimiento sin comprobante. Todo vencimiento cargado puede editarlo el operador o el administrador. | V1 |

**Carga de comprobantes**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-12 | Subir una foto o PDF; el sistema extrae código identificador, monto y fechas de vencimiento. | V1 |
| RF-13 | Asociar el comprobante a su obligación por el código identificador y crear o completar el vencimiento. | V1 |
| RF-14 | Lo leído precarga el formulario del vencimiento; el usuario lo revisa, corrige si hace falta y confirma. Nada leído se guarda sin confirmación. | V1 |
| RF-15 | Subida de comprobantes desde la app, de a uno o varios a la vez. | V1 |
| RF-16 | El comprobante queda adjunto al vencimiento para consultarlo. | V1 |
| RF-38 | El formulario tiene un menú desplegable "Tipo de comprobante" (Factura A, B, C, Ticket, Recibo, Remito, Nota de crédito, Nota de débito, Boleta de servicio, Boleta de impuesto, Sin comprobante, Otro). "Otro" habilita texto libre, que se usa solo en ese comprobante y no se agrega a la lista. Si el QR trae el tipo, viene precargado. | V1 |

**Pagos**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-17 | Registrar un pago con fecha, monto, moneda y medio de pago. Los débitos automáticos también los marca el usuario, porque pueden no hacerse por falta de fondos. | V1 |
| RF-18 | Pago parcial: queda el saldo pendiente y el usuario elige nueva fecha o recordatorio. | V1 |
| RF-19 | Cambiar el medio de pago desde el modal del vencimiento; impacta en los tableros. | V1 |
| RF-20 | Pago anual que cubre vencimientos futuros, mostrados como "cubierto por pago anual de (mes)", y sección de pagos anuales. | V2 |

**Recordatorios y avisos**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-21 | Vencimiento sin monto o sin fecha: recordatorios automáticos 7, 3, 2 y 1 día antes. | V1 |
| RF-22 | "Recordarme tal día" manual en cualquier vencimiento. | V1 |
| RF-23 | Resumen diario por mail a la mañana, a los destinatarios que configure la organización. Al administrador le indica además cuántos conflictos hay pendientes, con un link a la pantalla para resolverlos. | V1 |
| RF-24 | Alerta con al menos 2 días de anticipación cuando un monto supera el umbral fijado por el administrador. | V2 |

**Tableros y consultas**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-25 | Tablero diario, pantalla principal de ambos roles: total de hoy por cada medio de pago (dólares como uno más), total general en pesos y total en dólares por separado, atrasados, lo que vence hoy, lo que falta completar, y mañana y pasado mañana más chicos pero legibles (sección 13). | V1 |
| RF-26 | Señalar en el tablero los vencimientos sin monto o sin fecha. | V1 |
| RF-27 | Indicar si se viene un fin de semana o si un vencimiento cae en día no hábil, para decidir si pagar antes o después. | V1 |
| RF-28 | Vista de calendario mensual propia, armada con los vencimientos existentes; no se integra con calendarios externos. | V1 |
| RF-29 | Tablero de pagos del mes en curso por medio de pago. | V1 |
| RF-30 | Tablero comparativo mes anterior contra mes actual; el administrador habilita su vista al operador. | V2 |
| RF-31 | Historial de meses anteriores: qué se pagó, con qué códigos y descripciones. | V2 |
| RF-32 | PDF mensual descargable con todo lo pagado. | V2 |
| RF-33 | Lista de "facturas esperadas este período que todavía no se cargaron", con link al sitio de descarga. | V2 |

**Organización, usuarios y configuración**

| ID | Requerimiento | Versión |
| --- | --- | --- |
| RF-34 | Alta de una organización nueva con su primer administrador. | V1 |
| RF-35 | Gestión de usuarios y roles por el administrador. | V1 |
| RF-36 | Configuración: medios de pago, destinatarios de mail, feriados. | V1 |
| RF-37 | Configuración del umbral de alerta por monto. | V2 |
| RF-39 | Pestaña de configuración, solo para el administrador, para agregar, editar y quitar tipos de comprobante del menú. | V1 |

## 6. Requerimientos no funcionales

| ID | Categoría | Requerimiento |
| --- | --- | --- |
| RNF-01 | Multi-organización | Cada organización ve y modifica solo sus propios datos. Ningún error puede mostrar datos de otra organización. |
| RNF-02 | Seguridad | Acceso con usuario y contraseña; permisos según rol verificados en el servidor, no solo en la pantalla. |
| RNF-03 | Privacidad | Los comprobantes contienen datos de la organización (CUIT, montos, domicilios): se guardan con acceso restringido a sus usuarios. |
| RNF-04 | Plataforma | Aplicación web adaptable (responsive), usable desde computadora y desde el navegador del celular (para sacar la foto). El servidor expone sus funciones por una API, para que una futura app nativa la reutilice. Si se corta internet un rato, se puede seguir consultando y cargando; al volver la conexión, se sincroniza. |
| RNF-05 | Exactitud de fechas | Días hábiles calculados con el calendario de feriados de Argentina; zona horaria America/Buenos\_Aires. |
| RNF-06 | Monedas | Pesos y dólares se guardan y se muestran por separado, sin conversión automática. |
| RNF-07 | Confiabilidad de la lectura | Si la lectura de un comprobante no es segura, el sistema lo marca para revisión en lugar de inventar datos. |
| RNF-08 | Disponibilidad del aviso | El resumen diario se envía todos los días a la mañana, también si no hay vencimientos (con ese aviso). |
| RNF-09 | Trazabilidad | Cada movimiento (alta, edición, pago, confirmación de lectura, resolución de conflicto) registra autor, fecha y hora, y el valor anterior y el nuevo. El historial de cada vencimiento se puede consultar. Vale también para lo hecho sin conexión. |
| RNF-10 | Personalización (futuro) | La interfaz debe permitir aplicar colores y logo por organización sin cambiar el código. |

## 7. Alcance por versión

**Versión 1:** obligaciones recurrentes, vencimientos con 2do vencimiento y cuotas, carga manual, lectura de foto y PDF con confirmación del usuario, pagos parciales con medio de pago, recordatorios y resumen diario por mail, tablero diario, calendario, tablero de pagos del mes en curso, dos roles, varias organizaciones.

**Versión 2:** pago anual, alerta por monto alto, tablero comparativo y permiso de mes anterior, historial, PDF mensual, lista de facturas esperadas.

**Futuro (fuera de alcance por ahora):**

- Caja diaria con descuento de efectivo y saldos reales.
- Conversión de dólares a pesos con cotización del día (oficial y blue).
- Descarga automática de facturas desde los sitios de cada proveedor.
- Confirmación automática de lo leído, cuando la lectura demuestre ser confiable. Lectura con IA como un lector más.
- Personalización visual por organización.
- Avisos por otros canales (WhatsApp, notificaciones en el celular).
- App nativa para celular (Android, iOS), que use los mismos servicios que la versión web.


---

[Volver al inicio](../README.md)
