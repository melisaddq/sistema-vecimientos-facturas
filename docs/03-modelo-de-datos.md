# Modelo de datos

## 11. Modelo de datos (V1)

El modelo tiene 16 tablas en PostgreSQL. Todas, salvo `sesiones`, llevan `organizacion_id` para el Row-Level Security (D-13). Los campos son fijos (D-25).

```mermaid
erDiagram
    ORGANIZACIONES ||--o{ USUARIOS : tiene
    ORGANIZACIONES ||--o{ OBLIGACIONES : tiene
    OBLIGACIONES ||--o{ VENCIMIENTOS : genera
    VENCIMIENTOS ||--o{ PAGOS_APLICADOS : recibe
    PAGOS ||--o{ PAGOS_APLICADOS : "se aplica en"
    VENCIMIENTOS ||--o{ RECORDATORIOS : tiene
    VENCIMIENTOS ||--o{ COMPROBANTES : adjunta
    TIPOS_COMPROBANTE ||--o{ VENCIMIENTOS : clasifica
    MEDIOS_PAGO ||--o{ PAGOS : "se usa en"
```

Las tablas transversales (`auditoria`, `conflictos`, `envios_resumen`, `sesiones`) se relacionan con todas las demás y no se dibujan para no recargar el diagrama.

Un pago se vincula a los vencimientos que cubre mediante `pagos_aplicados`. Así se resuelven sin tablas extra el pago parcial (una fila por menos del total) y el pago anual de V2 (una fila por cada cuota cubierta).

**Convenciones**

- Identificadores UUID generados en el dispositivo: un registro creado sin conexión ya tiene su id definitivo y no choca con otros.
- Montos en `numeric(14,2)`, nunca en punto flotante, que redondea mal los centavos.
- Fechas de vencimiento en `date` (sin hora); momentos en `timestamptz`.
- Lo que tiene historia no se borra: se desactiva (`activo = false`) para no perder la auditoría.
- Las tablas operativas llevan `creado_por`, `creado_en` y `modificado_en` (no se repiten abajo).

### Núcleo

**obligaciones**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| nombre | texto | Ej.: "Luz local centro" |
| proveedor | texto | Empresa u organismo |
| codigo\_identificador | texto | Único dentro de la organización |
| categoria | lista | servicio, impuesto, proveedor, cuota, otro |
| periodicidad | lista | unica, mensual, bimestral, trimestral, semestral, anual, cuotas |
| cantidad\_cuotas | entero, opcional | Solo si la periodicidad es cuotas |
| regla\_fecha | lista | fija, variable |
| dia\_vencimiento | entero, opcional | 1 a 31, si la regla es fija |
| correr\_a\_dia\_habil | sí/no | Si cae en día no hábil, pasa al siguiente hábil |
| monto\_pactado | dinero, opcional | Se copia a los vencimientos generados |
| moneda | lista | ARS, USD |
| medio\_pago\_habitual\_id | uuid, opcional | → medios\_pago |
| url\_descarga | texto, opcional | Sitio de donde se baja la factura |
| activo | sí/no |  |

**vencimientos**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| obligacion\_id | uuid | → obligaciones. Un gasto único cargado a mano también tiene obligación (periodicidad única), que el sistema crea solo |
| periodo | texto | Ej.: "2026-12" |
| numero\_cuota | entero, opcional | Ej.: 3 (de cantidad\_cuotas) |
| fecha\_vto1 | fecha, opcional | En blanco: estado incompleto |
| monto\_vto1 | dinero, opcional | En blanco: estado incompleto |
| fecha\_vto2 | fecha, opcional |  |
| monto\_vto2 | dinero, opcional |  |
| moneda | lista | ARS, USD |
| estado | lista | incompleto, pendiente, impago\_con\_2do\_vto, vencido\_impago, pagado\_parcial, pagado, cubierto (V2) |
| medio\_pago\_previsto\_id | uuid, opcional | → medios\_pago. Alimenta el total por medio del tablero |
| tipo\_comprobante\_id | uuid, opcional | → tipos\_comprobante |
| tipo\_comprobante\_otro | texto, opcional | Si eligieron "Otro" (D-24) |
| numero\_comprobante | texto, opcional |  |
| notas | texto, opcional |  |

Además lleva pagar\_en\_2do (sí/no): el usuario eligió pagar en el 2do vencimiento. El saldo pendiente no se guarda: se calcula como monto vigente menos la suma de `pagos_aplicados`.

**pagos**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| fecha | fecha |  |
| monto | dinero |  |
| moneda | lista | ARS, USD |
| medio\_pago\_id | uuid | → medios\_pago |
| notas | texto, opcional |  |

**pagos\_aplicados**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| pago\_id | uuid | → pagos |
| vencimiento\_id | uuid | → vencimientos |
| monto\_aplicado | dinero | Parte del pago que cubre ese vencimiento |

**recordatorios**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| vencimiento\_id | uuid | → vencimientos |
| fecha | fecha | Día en que aparece en el resumen |
| origen | lista | automatico, manual |
| incluido\_en\_resumen | sí/no | Se marca al enviarse |

**comprobantes**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| vencimiento\_id | uuid, opcional | → vencimientos. Se completa al confirmar |
| archivo\_clave | texto | Ubicación en el almacenamiento de objetos (D-22) |
| nombre\_archivo | texto |  |
| tipo\_archivo | texto | Ej.: image/jpeg, application/pdf |
| tamano\_bytes | entero |  |
| origen\_lectura | lista | qr, texto\_pdf, ocr, manual |
| datos\_leidos | JSON | Lo que extrajo el lector, antes de la revisión |
| estado | lista | a\_revisar, confirmado, descartado |

### Configuración

**organizaciones**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| nombre | texto |  |
| tipo | lista | empresa, persona |
| zona\_horaria | texto | Por defecto America/Buenos\_Aires |
| hora\_resumen | hora | Ej.: 07:00 |
| umbral\_alerta | dinero, opcional | V2 (RF-24) |

**usuarios**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| nombre | texto |  |
| email | texto | Único en todo el sistema |
| hash\_contrasena | texto | Nunca la contraseña en sí (D-23) |
| rol | lista | operador, administrador |
| ve\_mes\_anterior | sí/no | Lo habilita el administrador (V2) |
| activo | sí/no |  |

**medios\_pago, tipos\_comprobante, destinatarios\_mail, feriados**

| Tabla | Campos (además de id y organizacion\_id) | Notas |
| --- | --- | --- |
| medios\_pago | nombre, activo | Se crean por defecto: efectivo, transferencia, depósito, débito automático |
| tipos\_comprobante | nombre, codigo\_arca (opcional), orden, activo | codigo\_arca permite reconocer el tipo desde el QR; editable solo por el administrador (RF-39) |
| destinatarios\_mail | email, activo | Reciben el resumen diario |
| feriados | fecha, descripcion | Una sola fila por fecha en cada organización (D-12) |

### Transversales

**auditoria** (una fila por cada campo que cambia)

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| tabla | texto | Ej.: vencimientos |
| registro\_id | uuid | Fila afectada |
| accion | lista | alta, edicion, desactivacion, pago, confirmacion\_lectura, resolucion\_conflicto |
| campo | texto, opcional |  |
| valor\_anterior | texto, opcional |  |
| valor\_nuevo | texto, opcional |  |
| usuario\_id | uuid | → usuarios |
| fecha\_dispositivo | timestamptz | Cuándo lo hizo la persona |
| fecha\_servidor | timestamptz | Cuándo llegó al servidor |
| sin\_conexion | sí/no | Si se hizo sin internet |

**conflictos**

| Campo | Tipo | Notas |
| --- | --- | --- |
| id | uuid |  |
| organizacion\_id | uuid | → organizaciones |
| tabla, registro\_id, campo | texto, uuid, texto | Qué dato está en conflicto |
| valor\_actual | texto | El que ya estaba en la base |
| valor\_entrante | texto | El que llegó al sincronizar |
| autor\_actual\_id, autor\_entrante\_id | uuid | → usuarios |
| estado | lista | pendiente, resuelto |
| valor\_elegido | texto, opcional | Lo que decidió el administrador |
| resuelto\_por, resuelto\_en | uuid, timestamptz |  |

**envios\_resumen y sesiones**

| Tabla | Campos | Notas |
| --- | --- | --- |
| envios\_resumen | id, organizacion\_id, fecha, destinatarios, estado (enviado, fallido), error | Prueba de que el resumen salió cada día (RNF-08) |
| sesiones | id, usuario\_id, hash\_token\_refresco, dispositivo, expira\_en, revocada | Mantiene la sesión sin conexión y permite cerrarla a distancia (D-23) |

### Cómo se detecta un conflicto (D-28)

Al editar un campo, el dispositivo guarda también el valor que tenía antes. Al sincronizar, el servidor compara ese valor con el actual de la base:

- **Coinciden:** nadie más lo tocó. Se aplica el cambio y se registra en `auditoria`.
- **No coinciden:** otra persona lo cambió mientras tanto. No se aplica; se crea una fila en `conflictos` y decide el administrador (D-18).

PowerSync sube solo el valor nuevo de cada campo, así que el valor anterior lo tiene que agregar nuestro código de subida.


---

[Volver al inicio](../README.md)
