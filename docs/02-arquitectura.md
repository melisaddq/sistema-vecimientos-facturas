# Arquitectura

## 10. Arquitectura (borrador)

El usuario trabaja siempre contra la base local de la PWA. Los cambios suben al servidor, que resuelve conflictos y escribe en PostgreSQL; PowerSync baja a cada usuario los datos de su organización.

```mermaid
flowchart TB
    U["Operador / Administrador"] -->|usa| PWA
    subgraph PWA["PWA (navegador de la PC o del celular)"]
        UI["Interfaz: pantallas y tableros"]
        LOC[("Base local SQLite: funciona sin conexión")]
        LEC["Lectores QR y OCR: cadena intercambiable"]
    end
    PWA -->|sube cambios| API["Servidor: monolito modular (API REST)"]
    PS["PowerSync Service"] -->|baja datos a cada usuario| PWA
    API -->|lee y escribe| PG[("PostgreSQL: Row-Level Security por organización")]
    PG -->|replicación lógica| PS
    API -->|envía el resumen diario| SMTP["Servidor SMTP"]
    API -->|guarda archivos| OBJ[("Almacenamiento de objetos")]
```

La sincronización queda detrás de una interfaz propia, igual que los lectores, para poder reemplazar PowerSync por una implementación propia sin tocar el resto (D-21). Los archivos de comprobantes van a almacenamiento de objetos (D-22) y la autenticación es propia (D-23). Al usar JPA con Row-Level Security, cada pedido fija en su transacción la organización del usuario antes de consultar la base; sin ese paso, las políticas de seguridad no saben a quién filtrar (D-38).


---

[Volver al inicio](../README.md)
