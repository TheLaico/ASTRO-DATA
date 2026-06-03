# AstroData Lab — README de Contexto para IA

## Qué es este proyecto
AstroData Lab es una plataforma de gestión de datos astronómicos con pipeline RAG. Permite a un único usuario administrador gestionar datos astronómicos, consultar la base de datos directamente, y hacer preguntas en lenguaje natural obteniendo respuestas generadas por IA basadas en el contenido científico almacenado.

## Repositorios
- `astrodata-frontend` — React SPA
- `astrodata-backend` — Python + FastAPI

## Stack
| Capa | Tecnología |
|---|---|
| Frontend | React, Aladin Lite |
| Backend | Python, FastAPI |
| Base de datos | MongoDB Atlas |
| Búsqueda vectorial | MongoDB Atlas Vector Search (HNSW, cosine, 384 dims) |
| Modelo de embeddings | `all-MiniLM-L6-v2` |
| LLM | Ollama (local) |

## Colecciones MongoDB
- `celestial_objects` — objetos astronómicos con coordenadas ra/dec hardcodeadas
- `documents` — entradas crudas de APOD (metadatos de fuente)
- `document_chunks` — texto en chunks con embeddings (usado para búsqueda vectorial)
- `query_history` — historial de consultas y respuestas del usuario

## Población de Datos
- **Script de seed** corre una sola vez antes del lanzamiento
- Llama a NASA APOD API → divide el campo `explanation` en chunks → genera embeddings → guarda en MongoDB
- ~100 entradas de APOD, ~20-30 objetos celestes con coordenadas hardcodeadas
- Después del seed, ninguna API externa se llama en runtime

## Dependencias Externas
- `NASA APOD API` — solo en el seed, key gratuita en api.nasa.gov
- `Aladin Lite` — librería de frontend, consume SIMBAD internamente, no requiere credenciales

## Secciones del Frontend
1. **Panel de administración** — CRUD completo sobre todas las colecciones de MongoDB
2. **Terminal de BD** — interfaz de consulta directa conectada al backend, soporta agregaciones y operaciones MongoDB
3. **Chat IA** — interfaz en lenguaje natural, el backend ejecuta el pipeline RAG y devuelve respuestas contextualizadas
4. **Mapa del universo** — visor Aladin Lite, exploración libre + `gotoObject()` para enfocar objetos específicos

## Flujo del Pipeline RAG
```
Pregunta del usuario
  → generar embedding (all-MiniLM-L6-v2)
  → $vectorSearch en document_chunks (top 5, cosine)
  → construir prompt con los chunks recuperados
  → LLM Ollama genera la respuesta
  → retornar al frontend
```

## Lo que NO está en v1
- Sin sistema de autenticación (usuario admin único, sin login)
- Sin Neo4j (relaciones en grafo entre objetos)
- Sin Qdrant / Weaviate (Vector Search maneja la búsqueda semántica)
- Sin ingesta de datos en tiempo real (solo seed)