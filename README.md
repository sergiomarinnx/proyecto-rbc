# Grafo de conocimiento gastronómico: recomendación y sustitución de ingredientes

Proyecto de Representación del Conocimiento (UCM). Construimos un grafo de conocimiento del dominio gastronómico que integra varias fuentes y lo usamos para **recomendar y sustituir ingredientes** por otros similares, teniendo en cuenta gustos y restricciones de los comensales (por ejemplo, alergias).

El grafo se organiza en tres capas:

1. **Química:** compuestos aromáticos (Wikidata, PubChem, ChEBI).
2. **Ingredientes y alérgenos:** ingredientes culinarios, alérgenos y datos nutricionales (TheMealDB, Open Food Facts).
3. **Recetas:** recetas reales que usan esos ingredientes (TheMealDB).

La idea de fondo: si dos ingredientes comparten compuestos aromáticos y no comparten alérgenos problemáticos, son buenos candidatos a sustituirse.

## Estado actual (borrador)

| Notebook | Contenido |
|---|---|
| [1_grafo_wikidata](notebooks/1_grafo_wikidata.ipynb) | Grafo básico compuestos–ingredientes desde Wikidata (SPARQL). Genera `flavor_ontology.ttl`. |
| [2_alineamiento_ontologias](notebooks/2_alineamiento_ontologias.ipynb) | Alineamiento con ChEBI, Wikidata y Darwin Core (`owl:sameAs`, `equivalentClass`...). Necesita la salida del 1. |
| [3_grafo_multifuente](notebooks/3_grafo_multifuente.ipynb) | Ontología `gastro:` e integración de Wikidata, PubChem, TheMealDB y Open Food Facts. Consultas SPARQL integradas. |
| [4_similitud_estructural](notebooks/4_similitud_estructural.ipynb) | Reconstruye el grafo, extiende la jerarquía a 4 niveles y calcula similitud estructural y relacional (Wu & Palmer, Path, Jaccard, híbrida). Genera `data/grafo_gastronomia_jerarquia.ttl`. |
| [5_embeddings](notebooks/5_embeddings.ipynb) | Embeddings TransE/TransH/TransD (PyKEEN) y comparación con las métricas del 4. Necesita la salida del 4. |

El borrador del proyecto está en [docs/borrador_proyecto.pdf](docs/borrador_proyecto.pdf).

## Cómo ejecutarlo

Requiere [uv](https://docs.astral.sh/uv/). Python 3.12 (fijado en `.python-version`; uv lo descarga si hace falta).

```bash
uv sync                      # crea .venv e instala las dependencias de uv.lock
uv run jupyter lab           # o abre los notebooks en VS Code con el kernel de .venv
```

Orden: el 1 antes que el 2; el 4 antes que el 5. El 3 y el 4 son independientes entre sí.

## Estructura

```
data/
├── *.ttl        # grafos generados por los notebooks (versionados para reproducibilidad)
└── cache/       # respuestas JSON cacheadas de las APIs (Wikidata, PubChem, TheMealDB, Open Food Facts)
notebooks/       # notebooks 1-5 y sbc_tools.py (utilidades de carga/guardado/visualización)
docs/            # borrador_proyecto.pdf (documento de diseño)
out/             # visualizaciones interactivas del grafo (HTML, abrir en el navegador)
```

Las visualizaciones de `out/` se versionan para poder consultarlas sin ejecutar nada. `sbc_tools.py` resuelve `data/` y `out/` respecto a la raíz del repo, así que los notebooks funcionan desde cualquier directorio.

## Reproducibilidad

Las fuentes son APIs en vivo. La primera ejecución de los notebooks 3 y 4 las consulta (varios minutos, necesita conexión) y guarda las respuestas en `data/cache/`; las siguientes las reutilizan. Si se borra la caché y se vuelve a descargar, las cifras pueden variar ligeramente. Los resultados de embeddings usan semilla 42.

## Autores

Mario Collazo Naranjo y Sergio Marín Muñoz.
