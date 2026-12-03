# Operaciones de la API

## 12. Operaciones de la API

La API es REST, en JSON, bajo la ruta `/api/v1`, y se documenta con OpenAPI (D-30). Las lecturas llegan por PowerSync desde la base local, así que la API se usa casi solo para escribir. Cada pedido lleva el token de sesión; la organización sale del token, nunca de lo que manda el cliente, y el Row-Level Security la vuelve a controlar en la base.

### Subida de cambios

`POST /sync/cambios` recibe en un lote todo lo que se hizo en el dispositivo: altas, ediciones y pagos sobre obligaciones, vencimientos, pagos, pagos aplicados, recordatorios y comprobantes.

| Dato de cada operación | Para qué sirve |
| --- | --- |
| id\_operacion | Identificador único. Si el dispositivo reintenta por un corte, el servidor no la aplica dos veces |
| tabla, registro\_id | Qué registro se toca |
| tipo | alta, edicion o desactivacion |
| valores\_nuevos | Solo los campos que cambiaron |
| valores\_anteriores | Lo que decía cada campo antes de editarlo (D-28) |
| fecha\_dispositivo, sin\_conexion | Para la auditoría |

```mermaid
flowchart LR
    A["Llega el lote"] --> B["Valida sesión y datos"]
    B -->|inválido o sin permiso| R["Rechaza: devuelve el motivo"]
    B --> C{"¿El valor anterior coincide con la base?"}
    C -->|sí| D["Aplica el cambio y lo registra en auditoría"]
    C -->|no| E["Crea conflicto: decide el administrador"]
```

La respuesta trae el resultado de cada operación: `aplicada`, `conflicto` (con el id del conflicto creado) o `rechazada` (con el motivo). Una operación rechazada o en conflicto no frena al resto del lote.

### Operaciones puntuales

**Sesión (D-23)**

| Operación | Quién | Recibe | Devuelve |
| --- | --- | --- | --- |
| `POST /auth/registro` | Público | Datos de la organización y del primer administrador | Organización creada y sesión iniciada (RF-34) |
| `POST /auth/login` | Público | Email y contraseña | Token de acceso (corto) y token de refresco (largo) |
| `POST /auth/refresco` | Con token de refresco | Token de refresco | Token de acceso nuevo |
| `POST /auth/logout` | Cualquier rol | — | Sesión revocada |
| `GET /auth/powersync-token` | Cualquier rol | — | Token para conectarse a PowerSync |
| `POST /auth/recuperar` | Público | Email | Mail con link para restablecer la contraseña |
| `POST /auth/restablecer` | Con link de recuperación | Contraseña nueva | Confirmación |

**Comprobantes (D-22)**

La fila del comprobante se crea por la subida de cambios; el archivo viaja aparte, cuando hay conexión.

| Operación | Quién | Recibe | Devuelve |
| --- | --- | --- | --- |
| `PUT /comprobantes/{id}/archivo` | Operador, administrador | Archivo (foto o PDF) | Confirmación con tamaño y tipo |
| `GET /comprobantes/{id}/archivo` | Operador, administrador | — | Link temporal de descarga |

**Conflictos e historial (D-18, D-29, RNF-09)**

| Operación | Quién | Recibe | Devuelve |
| --- | --- | --- | --- |
| `GET /conflictos?estado=pendiente` | Administrador | Filtro de estado | Conflictos con el historial de cada campo |
| `POST /conflictos/{id}/resolucion` | Administrador | Valor elegido: el actual, el entrante u otro | Conflicto resuelto y registrado en auditoría |
| `GET /auditoria?tabla=&registro_id=` | Operador, administrador | Registro a consultar | Historial de movimientos de ese registro |

**Usuarios y configuración (solo administrador)**

| Operación | Recibe | Devuelve |
| --- | --- | --- |
| `GET`, `POST /usuarios` | Nombre, email y rol del usuario nuevo | Usuario creado; recibe un mail para definir su contraseña |
| `PATCH /usuarios/{id}` | Rol, activo, ve\_mes\_anterior | Usuario actualizado |
| `PATCH /organizacion` | Nombre, hora del resumen, umbral de alerta (V2) | Organización actualizada |
| `GET`, `POST`, `PATCH /medios-pago` | Nombre, activo | Lista actualizada |
| `GET`, `POST`, `PATCH /tipos-comprobante` | Nombre, código ARCA, orden, activo (RF-39) | Lista actualizada |
| `GET`, `POST`, `PATCH /destinatarios-mail` | Email, activo | Lista actualizada |
| `GET`, `POST`, `PATCH /feriados` | Fecha, descripción | Lista actualizada |
| `GET /reportes/mensual/{periodo}` | Mes | PDF con lo pagado (V2, RF-32) |

La configuración se edita solo con conexión (D-31): son cambios poco frecuentes del administrador y así no generan conflictos.

### Tareas programadas del servidor

No son pedidos de la API: el servidor las ejecuta solo.

| Tarea | Cuándo | Qué hace |
| --- | --- | --- |
| Generar vencimientos | Una vez por día | Crea los vencimientos futuros de cada obligación recurrente (RF-06) |
| Actualizar estados | Una vez por día, a la madrugada | Pasa a 2do vencimiento o a vencido impago lo que venció sin pago |
| Resumen diario | A la hora configurada por cada organización | Arma y envía el mail; registra el envío (RF-23, RNF-08) |

### Errores

Todos los errores devuelven el mismo formato: un código y un mensaje legible.

| Código HTTP | Cuándo |
| --- | --- |
| 400 | Datos inválidos |
| 401 | Sin sesión o sesión vencida |
| 403 | El rol no tiene permiso |
| 404 | No existe, o es de otra organización |
| 409 | Conflicto con el estado actual |


---

[Volver al inicio](../README.md)
