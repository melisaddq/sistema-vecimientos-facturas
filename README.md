# Sistema de vencimiento de facturas

Sistema web para que una empresa o una persona lleve todos sus vencimientos de pago en un solo lugar: facturas de servicios, impuestos, proveedores y cuotas. Lee comprobantes por QR o foto, avisa con anticipación qué hay que pagar, muestra cuánto sale por día y por medio de pago, y sigue funcionando si se corta internet.

> **Estado:** documentación de análisis y diseño de la versión 1. Todavía no hay código.

## El problema

El seguimiento de vencimientos se hace hoy en una planilla de Excel revisada a mano todos los días: se descargan las facturas una por una, se tipean montos y fechas, y no hay avisos. Depende de la memoria de quien lo lleva.

## Documentación

| Documento | Contenido |
| --- | --- |
| [Requerimientos](docs/01-requerimientos.md) | Proceso actual, actores, modelo conceptual, requerimientos funcionales y no funcionales, alcance por versión |
| [Arquitectura](docs/02-arquitectura.md) | Componentes del sistema y cómo se comunican |
| [Modelo de datos](docs/03-modelo-de-datos.md) | Tablas, campos, relaciones y detección de conflictos |
| [API](docs/04-api.md) | Operaciones REST, subida de cambios, tareas programadas, errores |
| [Diseño visual](docs/05-diseno-visual.md) | Tablero principal, colores e interacción |
| [Plan de pruebas](docs/06-plan-de-pruebas.md) | Áreas críticas y tipos de prueba |
| [Preguntas abiertas](docs/07-preguntas-abiertas.md) | Lo resuelto y lo que queda por investigar |
| [Registro de decisiones](docs/decisiones.md) | Las 38 decisiones de diseño, con su motivo y las alternativas descartadas |

## Decisiones principales

- Backend en Java con Spring Boot; frontend en React con TypeScript.
- Aplicación web instalable (PWA) que funciona sin conexión y sincroniza al volver.
- Servidor como monolito modular con API REST; PostgreSQL compartida con Row-Level Security por organización.
- Sincronización con PowerSync Open Edition, detrás de una interfaz propia para poder reemplazarla.
- Conflictos combinados por campo; si dos personas cambiaron el mismo dato, decide el administrador.
- Lectura de comprobantes en cadena: QR, después OCR, siempre con confirmación del usuario.

## Próximos pasos

- [ ] Plan de despliegue: dónde corre, costos y copias de seguridad.
- [ ] Implementación de la versión 1.

## Forma de trabajo

Proyecto personal para practicar el ciclo de vida completo del software, con foco en el análisis de requerimientos y el diseño de arquitectura. Cada decisión se toma comparando alternativas y queda registrada con su motivo.
