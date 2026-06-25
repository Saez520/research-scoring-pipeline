# Día — Research & Scoring Pipeline

> Pipeline que investiga entidades en múltiples fuentes web, extrae datos
> estructurados, los puntúa contra una rúbrica configurable y devuelve un
> ranking en JSON.

El motor es **ciego al dominio**. Todo lo específico —qué se evalúa, dónde se
busca, qué se extrae y con qué criterios se puntúa— vive en un archivo de config
externo. Cambias el config y reapuntas el pipeline a otro dominio sin tocar el
motor.

---

## Arquitectura

```
        config.<dominio>.yaml
        queries · fuentes · atributos · rúbrica · exclusiones · output
                          │
                          │  parametriza cada paso
                          ▼
  [1] queries → [2] búsqueda → [3] deep → [4] extracción → [5] scoring → ranking
      base          multi-       research    estructurada     con           JSON
                    fuente       por           (atributos)    rúbrica       (ordenado
                    (search+     entidad                      (0–10)         por score)
                    fetch)       (fetch+lectura)
```

Cada paso lo ejecuta un agente LLM siguiendo `dia.md`. **La búsqueda y el fetch
los hace la herramienta de search del runtime; el razonamiento** —generar
queries, decidir qué URL abrir, leer las páginas, extraer atributos y aplicar la
rúbrica— **lo hace el modelo.** No hay otra capa.

---

## Componentes

Descritos por lo que son, no por lo que suenan.

### `dia.md` — definición del agente

La definición del agente: un prompt estructurado con frontmatter (`mode`,
`temperature: 0.1`, permisos) que orquesta el pipeline. El **agente en ejecución**
es esto más el modelo que lo interpreta, el runtime de agentes (OpenCode / Claude)
y la herramienta de búsqueda. `dia.md` es la pieza versionable de ese conjunto:
define el *proceso* —los 5 pasos, las restricciones, cómo cargar el config— y
ninguna lógica de dominio.

La `temperature: 0.1` reduce la variación entre corridas; no la elimina. El
"determinismo" del scoring depende de que la rúbrica sea binaria/contable (ver
abajo), no del motor en sí.

### `config.<dominio>.yaml` — configuración de dominio

YAML que parametriza todo lo específico:

| clave | qué define |
|-------|------------|
| `query_templates` | queries base de búsqueda |
| `fuentes` | tiers de fuentes a recorrer |
| `atributos_extraccion` | campos a extraer de cada entidad |
| `rubrica` | dimensiones de scoring, máximos y reglas |
| `umbral_minimo` | score mínimo para entrar al output |
| `exclusiones` | descartes automáticos (y excepciones) |
| `limite_deep_research` | tope de entidades investigadas por corrida |
| `output_file` | nombre del JSON de salida |

El motor lo lee al arrancar. Dominio nuevo = copiar el config, editarlo, correrlo.
Cero cambios al motor.

### Capa de búsqueda (search + fetch) — intercambiable

El pipeline depende de dos *capacidades*, no de una herramienta concreta:
**búsqueda web** (query → resultados) y **fetch de contenido** (URL → texto). El
agente usa lo que el runtime tenga disponible:

- **`web_search` nativo** de Claude Code / la app de Claude — preferido cuando está disponible.
- **`ferris-search`** — MCP self-hosted en Rust ([`lispking/ferris-search`](https://github.com/lispking/ferris-search)).
  Búsqueda multi-motor (fan-out a Bing, DuckDuckGo, Brave, etc.) + 6 fetchers de
  contenido. Útil como fallback en redes corporativas, regiones restringidas o
  setups air-gapped donde la búsqueda nativa no responde.
- **Cualquier otro MCP** que exponga search + fetch.

Sea cual sea, lo que hace es búsqueda léxica por keywords sobre motores de
búsqueda más descarga de páginas. **No** hay índice vectorial, embeddings ni RAG;
el modelo razona sobre el texto crudo que la herramienta devuelve. El output
registra qué herramienta se usó (`herramienta_busqueda`), porque el backend de
búsqueda afecta qué resultados aparecen.

### Output JSON — ranking

Lista de entidades que superaron `umbral_minimo`, ordenada por `fit_score`
descendente. Schema genérico; las claves de `atributos` las define el config:

```json
{
  "entidad": "Provider A",
  "categoria": "una de config.categorias",
  "fit_score": 8,
  "por_que_encaja": "Justificación corta + datos crudos que dieron puntos",
  "resumen": "1-2 frases: qué es / qué hace",
  "atributos": { "...": "claves = config.atributos_extraccion" },
  "fuente_url": "https://...",
  "url_oficial": "https://...",
  "fecha_consulta": "2026-06-08 | No especificada",
  "herramienta_busqueda": "web_search nativo | ferris-search | <otro>",
  "activa": true
}
```

---

## Flujo de ejecución (detalle)

1. **Queries** — el agente toma `query_templates` y las expande con términos del dominio.
2. **Búsqueda multi-fuente** — recorre todos los tiers de `fuentes` con la herramienta de search disponible y junta URLs candidatas.
3. **Deep research** — por cada URL (hasta `limite_deep_research`): fetch + lectura, más una búsqueda separada por entidad para contexto.
4. **Extracción** — llena las claves de `atributos_extraccion`. Atributo no hallado → `"no encontrado"` (no se infiere).
5. **Scoring** — aplica `rubrica` tal cual. Criterios binarios/contables → puntaje determinista; criterios comparativos → umbral del config + dato crudo anotado en `por_que_encaja`. Filtra por `umbral_minimo`.
6. **Output** — escribe `output_file`, ordenado por `fit_score`.

---

## Instalación

### Herramienta de búsqueda

El pipeline necesita search + fetch. Si tu runtime ya trae `web_search` nativo
(Claude Code, app de Claude), **no necesitas instalar nada más** — el agente lo
usa directo.

Si tu entorno no tiene búsqueda nativa (red corporativa, región restringida,
air-gapped), instala un MCP de búsqueda. Ejemplo con `ferris-search` (requiere
**Rust**; el repo **no publica binarios precompilados**, así que el instalador
compila desde fuente):

```bash
# Linux / macOS — instalador one-liner (compila vía cargo, registra el MCP en Claude Code)
curl -fsSL https://raw.githubusercontent.com/lispking/ferris-search/main/install.sh | bash
```

```bash
# Alternativa con más control: clonar y compilar a mano
git clone https://github.com/lispking/ferris-search
cd ferris-search
cargo install --path .          # binario -> ~/.cargo/bin/ferris-search
which ferris-search             # verifica la ruta
```

> El one-liner ejecuta un script remoto vía `curl | bash`. Si prefieres auditarlo
> antes, usa la alternativa de clonar + `cargo install --path .` (mismo requisito
> de Rust). En Windows el repo trae `install.ps1`.

**Motores y API keys (ferris-search):** la mayoría funcionan sin key (Bing,
DuckDuckGo, Baidu, etc.). Requieren key vía env var: **Brave** (`BRAVE_API_KEY`),
**Exa** (`EXA_API_KEY`), **Firecrawl**, **Jina**, **Tavily**. `GITHUB_TOKEN` es
opcional (sube el rate limit de los engines de GitHub).

Conectarlo como MCP en Claude Code:

```bash
claude mcp add -s user ferris-search $(which ferris-search) \
  -e DEFAULT_SEARCH_ENGINE=duckduckgo \
  -e ALLOWED_SEARCH_ENGINES=duckduckgo,bing
```

O en la config JSON del cliente MCP:

```json
{
  "mcpServers": {
    "ferris-search": {
      "command": "/home/<usuario>/.cargo/bin/ferris-search",
      "env": { "DEFAULT_SEARCH_ENGINE": "bing" }
    }
  }
}
```

### Correr el pipeline

```bash
run                                # default: lee ./config.yaml
run config.payment-gateways.yaml   # o apunta a un config específico
```

(`busca` y `ejecuta` son equivalentes a `run`.) Al terminar, el agente escribe el
`output_file` del config y reporta cuántas entidades evaluó y con qué herramienta
de búsqueda.

---

## Definir tu propia rúbrica / dominio

Copia un config existente y edita las claves. Ejemplo genérico para evaluar
proveedores SaaS (research sobre N proveedores → extrae features/precio/
condiciones → puntúa contra requisitos):

```yaml
dominio:
  nombre: "Evaluación de proveedores SaaS"
  descripcion: "Research sobre N proveedores; extrae features/precio/condiciones; puntúa contra requisitos."

entidad_termino: "proveedor"

# qué buscar
query_templates:
  - "best <categoría> providers 2026 comparison"
  - "<categoría> pricing fees"
  - "site:g2.com <categoría>"

# dónde buscar (por tiers; agrupa fuentes con mismo dueño)
fuentes:
  - tier: 1
    nombre: "Sitios oficiales (pricing + docs)"
    ejemplos: ["proveedor-a.com", "proveedor-b.com"]
  - tier: 2
    nombre: "Agregadores de reseñas"
    ejemplos: ["g2.com", "capterra.com"]

# qué extraer de cada proveedor
atributos_extraccion:
  - features
  - precio
  - condiciones      # lock-in, permanencia, SLA
  - soporte

# cómo puntuar (0–10). Binario/contable = determinista.
rubrica:
  - dimension: "Cobertura de features (máx 4)"
    max: 4
    reglas:
      - "+1 por cada feature requerida soportada, hasta 4 pts"
  - dimension: "Precio y condiciones (máx 3)"
    max: 3
    reglas:
      - "+1 si el precio es público"
      - "+1 si NO exige lock-in"
      - "+1 si está dentro del presupuesto objetivo"
  - dimension: "Soporte (máx 3)"
    max: 3
    reglas:
      - "+1 por canal de soporte relevante (chat/email/tel), hasta 3 pts"

umbral_minimo: 5
output_file: "proveedores_output.json"
```

### Reglas de diseño

- **Mantén la rúbrica binaria/contable** donde puedas. Es lo que preserva la
  reproducibilidad. Criterios tipo "competitivo" o "bueno" dependen del juicio
  del modelo y varían más entre corridas.
- **No infieras atributos.** El motor anota `"no encontrado"` cuando el dato no
  está explícito; no lo rellenes en la rúbrica.
- **Las fuentes van por tier.** Si dos fuentes comparten dueño o catálogo de
  datos, agrúpalas y triangula; no las cuentes como señales independientes.
- **El backend de búsqueda es un eje de variación.** Distintas herramientas
  (nativa vs MCP, motor A vs B) indexan cosas distintas. Por eso el output
  registra `herramienta_busqueda`: dos corridas solo son comparables si usaron el
  mismo backend.

> Este repo incluye `config.payment-gateways.yaml` como ejemplo completo y
> funcional de un dominio real.
