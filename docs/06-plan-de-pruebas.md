# Plan de pruebas

## 14. Plan de pruebas

Las pruebas se concentran donde un error cuesta plata o confianza. Las de aceptación se hacen con usuarios reales: ex compañeros de trabajo que llevaban este proceso.

| Área crítica | Qué se prueba | Tipo |
| --- | --- | --- |
| Manejo de dinero | Montos con centavos, pagos parciales, saldo pendiente, un pago aplicado a varios vencimientos | Unitaria e integración |
| Sumas por medio de pago | Total de cada medio; el total general en pesos es la suma de los medios en pesos; los dólares nunca se mezclan | Unitaria e integración |
| Aprobación de conflictos | Se crea un conflicto solo si dos personas cambiaron el mismo dato; solo el administrador lo resuelve; queda en auditoría; aparece en el resumen diario | Integración |
| Usabilidad | Usuarios reales cargan un comprobante, registran un pago y completan un incompleto, en PC y en celular, sin ayuda | Aceptación |
| Calendario | Cada vencimiento aparece en su día con el color de su estado; los corrimientos por fin de semana y feriado se ven bien | Integración y aceptación |

**Otras áreas críticas**

| Área | Qué se prueba | Tipo |
| --- | --- | --- |
| Fechas y días hábiles | Día 10 en domingo o feriado pasa al siguiente hábil; fin de mes; años bisiestos | Unitaria |
| Estados del vencimiento | Cada transición del diagrama, incluida la regla del 2do vencimiento (D-33) | Unitaria |
| Aislamiento entre organizaciones | Un usuario nunca ve ni modifica datos de otra organización, aunque lo intente a propósito | Integración |
| Sin conexión | Cargar y pagar sin internet; al volver, se sincroniza todo y un reintento no duplica pagos | Integración |


---

[Volver al inicio](../README.md)
