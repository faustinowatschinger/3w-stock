# 3W Stock

Sistema de stock y gestión comercial para 3W, una empresa de refrigeración industrial. Reemplaza un programa de escritorio en Visual FoxPro sin migrar los datos a otro formato: los archivos que ya existían siguen siendo la fuente de verdad, y encima se montó una aplicación multiusuario con sincronización en tiempo real.

> Este repositorio es una vitrina: documenta el proyecto, no contiene su código. El código y los datos son de 3W.

![Repuestos](assets/repuestos.png)

## El problema

El inventario de repuestos, los clientes, los pedidos y los presupuestos vivían en un programa de Visual FoxPro de varias décadas:

- Monolítico y atado a una sola PC: no había forma de que dos personas de la oficina trabajaran a la vez.
- Los datos estaban en archivos que la gente también abría en Excel, y ese hábito no se podía romper.
- Cada presupuesto o pedido se armaba a mano fuera del sistema.

Migrar todo a una base de datos nueva implicaba un corte de operación y perder la compatibilidad con Excel. La restricción de diseño fue la contraria: **modernizar sin mover los datos de lugar ni cambiarles el formato**.

## Qué se construyó

- **Un servidor Node.js** que es el único proceso autorizado a escribir los archivos. Lee todos los CSV a memoria al arrancar y expone una API REST por módulo.
- **Una app de escritorio Electron + React** que se instala en cada PC de la oficina. No escribe nada a disco: todo pasa por la API.
- **Sincronización en vivo por WebSocket**: cuando una PC graba, las demás refrescan la vista afectada sin recargar.
- **Exportadores a PDF, Word y Excel** para listados de stock, pedidos, presupuestos, mano de obra y recibos.

Módulos: repuestos (con ajuste rápido de stock y alerta de bajo mínimo), clientes, pedidos, presupuestos, mano de obra y recibos.

## Arquitectura

```mermaid
flowchart LR
    subgraph PCS["PCs de la oficina"]
        A["App Electron + React"]
        B["App Electron + React"]
        C["App Electron + React"]
    end

    subgraph SRV["Servidor (una sola instancia en la red local)"]
        API["API REST<br/>Express"]
        STORE["CsvStore<br/>cache + mutex por archivo<br/>+ escritura atómica"]
        WS["WebSocket /ws"]
    end

    subgraph DISK["Disco del servidor"]
        CSV["Archivos CSV<br/>(formato original, fuente de verdad)"]
        BAK["Backups rotados<br/>antes de cada escritura"]
    end

    A & B & C -- "HTTP" --> API
    API --> STORE
    STORE -- "backup → .tmp → rename" --> CSV
    STORE --> BAK
    STORE -- "csv-changed" --> WS
    WS -. "broadcast" .-> A & B & C
```

El ciclo central: una PC graba → el servidor toma el lock del archivo, guarda un backup, escribe a un temporal y lo renombra (operación atómica) → avisa por WebSocket qué archivo cambió → cada PC vuelve a pedir solo la sección afectada.

## Decisiones técnicas

**CSV como fuente de verdad, con round-trip byte a byte.** El parser y el serializador respetan exactamente el formato que generaba FoxPro: fin de línea CRLF, comillas RFC 4180, padding y formato numérico. Un test lee cada archivo real, lo vuelve a serializar y compara contra el original; tiene que dar idéntico para todos antes y después de cualquier cambio al parser. Por eso los archivos se pueden seguir abriendo en Excel.

**Concurrencia sin base de datos.** Un solo proceso escribe, con un mutex por archivo. Las operaciones que tocan varios archivos (cabecera y detalle de un pedido) toman los locks en orden alfabético para evitar deadlocks. La escritura es `archivo.tmp` → `rename()`: si el proceso muere a mitad de camino, el original queda intacto. El trade-off asumido es *last-write-wins*, aceptable para una oficina chica.

**IDs heredados.** Los identificadores internos se reservan desde un archivo de contadores y se codifican en base 36 de cinco caracteres, el mismo formato que usaba el sistema viejo, para que convivan registros nuevos y antiguos.

**Payload de sincronización mínimo.** El WebSocket solo informa qué archivo cambió, no los datos. El cliente mapea el archivo a la sección que corresponde y la vuelve a pedir. Si la conexión se cae, reintenta con backoff exponencial y la interfaz muestra el estado.

**Backups automáticos.** Antes de cada escritura se guarda una copia con timestamp, con rotación por archivo.

## Stack

| Capa | Tecnología |
|---|---|
| Servidor | Node.js, Express, `ws` |
| Almacenamiento | Archivos CSV del sistema original, sin base de datos |
| Exportación | `pdfkit`, `docx`, `exceljs` |
| Escritorio | Electron, React, Vite |
| Distribución | Instalador NSIS para Windows con `electron-builder` |
| Servidor en la oficina | Raspberry Pi con PM2, o una PC de la red local |

## Qué cambió para la operación

- Varias personas trabajan sobre el mismo stock al mismo tiempo, y cada una ve los cambios de las otras en el momento.
- Los repuestos por debajo del mínimo se marcan solos y se pueden filtrar.
- Presupuestos, pedidos y recibos salen del sistema como PDF, Word o Excel en vez de armarse a mano.
- Los datos siguen en el mismo formato de siempre: nada quedó encerrado en una base nueva y Excel sigue sirviendo.
- Cada escritura deja un backup, así que un error de carga se puede deshacer.

| Clientes | Presupuestos |
|---|---|
| ![Clientes](assets/clientes.png) | ![Presupuestos](assets/presupuestos.png) |

*Capturas tomadas de una corrida local con datos ficticios.*

## Próximos pasos

- Cuenta corriente de clientes y reportes (stock valorizado, ventas por período).
- Espejo de una sola vía hacia PostgreSQL, para que los datos de stock queden junto a los de la plataforma de monitoreo de 3W y se puedan consultar con IA, sin tocar el CSV como fuente de verdad.

## Rol

Diseño, desarrollo y despliegue de punta a punta por Faustino Watschinger: relevamiento del sistema anterior, arquitectura, servidor, app de escritorio, exportadores, empaquetado e instalación en la oficina.
