---
apwc:
  code: "AW1116Mnbz13GHPBESGDJ"
  contentHash: "sha256:10973d6bb85d683d46abbccec47900ce53f30a8d4f7272a3dded2cb037d316cb"
  parentApwc: "AW1116Mn4R12GHPBESGDk"
  previousHash: "sha256:c91d3d522fac8ed7c78879eb357a86035ae1e1e4a30c84a8a4e15d9cb7823cfd"
  subjectDid: "did:apw:geroiloyola.github.io:publications:apwc-1-0-identidad-criptografica-y-versionada-para-cada-sitio-web:v2"
  version: 2
description: "Por qué la web actual olvida qué cambió en una página y cómo resolvemos técnicamente con APWC 1.0 en Portaless."
flairs:
  - "portaless"
  - "apwc"
  - "arquitectura"
  - "soberania"
lang: "es"
provenance:
  dids: []
  display: true
  type: "manual"
pubDate: "2026-12-03"
title: "APWC 1.0 Identidad criptografica y versionada para cada sitio web"
---
Esta es la primera publicación de este sitio emitida con un código **APWC 1.0** (*Air Portaless Websites Code*). No es un adorno en el pie de página ni un número de serie interno: es el mecanismo con el que cada pieza de contenido en Portaless deja de ser una URL mutable sin memoria y pasa a tener una **identidad verificable por versión**.

## El problema que la web nunca resolvió

En la web tradicional, una URL apunta a lo que sea que el servidor decida responder *hoy*. Un artículo puede publicarse con rigor en Enero, ganar enlaces, citas y reputación durante meses, y en Octubre ser editado en silencio para inyectar enlaces maliciosos, propaganda o texto generado sin revisión.

Para el navegador, los buscadores y los agentes de IA, la URL sigue siendo la misma. **La reputación histórica queda pegada a una dirección, no al contenido que la mereció.**

Los sistemas de identidad descentralizada como `did:apw` resuelven *quién* controla un dominio, pero faltaban dos piezas prácticas:

1. **Identidad inmediata sin infraestructura previa:** un sitio estático recién desplegado en GitHub Pages, antes siquiera de anclar un registro DNS TXT, necesita poder emitir identificadores verificables desde el minuto uno.
2. **Linaje de versiones (`v1 → v2`):** distinguir criptográficamente entre la versión 1 de una página y su versión 2, sin perder la continuidad histórica ni mezclar sus reputaciones.

## De LTPC a APWC 1.0

El diseño de APWC nace de adaptar **LTPC**, una arquitectura creada originalmente para trazabilidad comercial y transaccional (órdenes, pagos, envíos y facturas con capacidad de escala de 518 quintillones de registros) creada también por @geroiloyola.

En lugar de mezclar mundos, separamos responsabilidades:

* **LTPC** identifica transacciones comerciales (*cuándo, quién, dónde, qué y cómo* en comercio y logística).
* **APWC** traslada esa misma disciplina estructural a la **web soberana**: páginas, publicaciones, medios, plugins y políticas de agentes IA.

El resultado es un identificador compacto de **21 caracteres**, autocontenido, legible por humanos, libre de bases de datos centrales y **100 % codificado en Base-58**.

## Anatomía técnica de un código APWC 1.0

Todos los caracteres pertenecen al alfabeto Base-58 estricto (`123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz`), que excluye deliberadamente `0`, `O`, `I` y `l` para evitar errores visuales o de transcripción.

```text
AW TTTTTTTT VV HH EE SS CC K
│  │        │  │  │  │  │  └─ K  (1 char) : Checksum SHA-256 mod 58
│  │        │  │  │  │  └──── CC (2 chars): Canal de creación
│  │        │  │  │  └─────── SS (2 chars): Alcance / Idioma / Región
│  │        │  │  └────────── EE (2 chars): Tipo de entidad web
│  │        │  └───────────── HH (2 chars): Runtime / Host
│  │        └──────────────── VV (2 chars): Número de revisión (v1..v3363)
│  └───────────────────────── TTTTTTTT (8): Timestamp epoch desde 2025-01-01
└──────────────────────────── AW (2 chars): Prefijo fijo (Air Portaless Websites)
```

### Desglose de cada segmento

| Segmento | Largo | Función técnica | Valores en APWC 1.0 |
|---|---|---|---|
| **`AW`** | 2 | Prefijo de protocolo | Fijo (`AW`) |
| **`TTTTTTTT`** | 8 (Base-58) | Segundos transcurridos desde `2025-01-01T00:00:00Z` | $58^8 \approx 1.28 \times 10^{14}$ segundos (~4 millones de años) |
| **`VV`** | 2 (Base-58) | Revisión / secuencia | Hasta 3,363 versiones por documento |
| **`HH`** | 2 (Base-58) | Entorno de hospedaje (*Host*) | `GH` (GitHub Pages), `CF` (Cloudflare), `ND` (Nodo), `DK` (Docker), `LC` (Local) |
| **`EE`** | 2 (Base-58) | Entidad web (*Entity*) | `ST` (Sitio), `PG` (Página), `PB` (Publicación), `MD` (Media), `PL` (Plugin), `AP` (Política de Agentes) |
| **`SS`** | 2 (Base-58) | Alcance (*Scope*) | `ES`, `EN`, `GL` (Global), `CL`, `US`, etc. |
| **`CC`** | 2 (Base-58) | Canal de emisión (*Channel*) | `WB` (Estudio Web), `MB` (Editor Móvil), `MC` (Agente MCP), `GD` (GitHub Direct), `SH` (CLI) |
| **`K`** | 1 (Base-58) | Integridad estructural | $\text{SHA-256}(\text{primeros 20 chars}) \bmod 58$ |

Un detalle clave: **no hace falta consultar ninguna base de datos para decodificar un APWC**. Con solo leer los 21 caracteres, cualquier cliente o agente sabe exactamente cuándo se emitió la versión, qué número de revisión es, desde qué infraestructura nació, qué tipo de entidad representa y si el código está íntegro.

## Cómo funciona el linaje `v1 → v2` y la herencia de reputación

Un código APWC por sí solo identifica una emisión; su verdadero poder aparece cuando se acopla al **hash del contenido** y al **DID versionado del sujeto**.

En el frontmatter de cada publicación o página en Portaless, el bloque `apwc` se registra así:

```yaml
apwc:
  code: AW3Km9Wp4R12GHPBESGDX
  subjectDid: did:apw:geroiloyola.github.io:publications:apwc-1-0-identidad-y-linaje-web:v1
  version: 1
  contentHash: sha256:9f86d081884c7d659a2feaa0c55ad015...
```

A partir de ahí, el ciclo de vida sigue tres reglas deterministas:

1. **Idempotencia:** si guardas sin modificar el contenido real (el `contentHash` no cambia), la versión y el código APWC permanecen intactos. No se inflan versiones vacías.
2. **Evolución encadenada (`v1 → v2`):** cuando el contenido cambia y el `contentHash` difiere, Portaless incrementa la versión a `v2`, genera un nuevo código APWC y registra `parentApwc` apuntando al código de `v1` junto con su `previousHash`.
3. **Fallback soberano sin DNS:** si un sitio aún no tiene un `did:apw` anclado por DNS TXT, Portaless construye el identificador usando el código APWC de nivel sitio (`did:apwc:<siteApwc>:publications:<slug>:v1`). Ningún sitio nace anónimo ni sin trazabilidad.

### Qué significa esto para `vera-trust-stack`

Cuando un índice de testigos (*Witness Index*) evalúa una página:

* La reputación acumulada por `v1` queda **congelada en la historia** vinculada a su `contentHash` exacto.
* Al publicarse `v2`, hereda la línea base de `v1` como antecedente (*prior*), pero comienza a recibir sus propias atestaciones.
* Si `v2` degrada su calidad, introduce afirmaciones sin sustento o es marcada como insegura, queda constancia auditable de **en qué versión ocurrió el quiebre**, sin falsificar lo que `v1` fue en su momento.

## Cero dependencias, 100 % verificable en estático

Toda la implementación de APWC 1.0 en Portaless (`src/lib/apwc.ts`) funciona de forma isomórfica tanto en navegador (Web Crypto API) como en Node, sin dependencias externas, y se expone de manera *fail-closed* en los endpoints públicos (`/publications.json`, `/explore.json` y `/.well-known/did.json`): los borradores y contenidos privados jamás filtran códigos ni metadatos antes de publicarse.

Además, el mismo mecanismo protege las reglas que gobiernan a las IAs que operan sobre el sitio: el manifiesto `/.well-known/portaless-agent-policy.json` también evoluciona bajo APWC con tipo de entidad `AP` (*Agent Policy*).

---

Con este post inauguramos la cadena `v1` en producción. A partir de hoy, cada artículo, página y actualización en este portal dejará un rastro criptográfico verificable de su historia — pensado tanto para lectores humanos como para los agentes que recorren la web.