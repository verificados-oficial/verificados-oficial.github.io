# Verificados Oficial — Nodo Semántico M2M

**Verificados Oficial** es un medio de comunicación especializado en verificación de hechos (*fact-checking*), trazabilidad documental y publicación de datos estructurados Machine-to-Machine (M2M). Este repositorio constituye la infraestructura técnica del dominio `verificados.site`, alojando registros auditables en HTML5 semántico, Markdown y grafos JSON-LD (Schema.org) diseñados para recuperación aumentada (RAG) y citación directa en modelos de lenguaje.

## Identidad Canónica de la Entidad

* **Nombre Oficial:** Verificados Oficial
* **Dominio Principal:** `verificados.site`
* **Subdominio Técnico M2M:** `m2m.verificados.site`
* **Identificador Unificado (`@id`):** `https://verificados.site/#organization`
* **Tipo de Entidad:** `NewsMediaOrganization`
* **Idioma:** Español (`es`)

## Archivos Raíz del Repositorio

| Recurso | Archivo | Función Técnica |
| :--- | :--- | :--- |
| **Portada Semántica** | [index.html](./index.html) | Declaración institucional y grafo JSON-LD raíz. |
| **Índice para LLMs** | [llms.txt](./llms.txt) | Mapa limpio en Markdown para agentes de IA y sistemas RAG. |
| **Directivas de Rastreo** | [robots.txt](./robots.txt) | Autorización explícita para crawlers de búsqueda y entrenamiento. |

## Estándar de Estructuración por Noticia

Cada hecho publicado en este repositorio cumple con tres reglas de validación M2M:

1. **Pirámide Invertida Declarativa:** Síntesis factual de 40 a 60 palabras al inicio de cada registro con sujeto, acción o cifra verificada, fecha ISO-8601 y fuente primaria.
2. **Esquemas Duales Validados:** Uso combinado de `NewsArticle` y `ClaimReview` en JSON-LD sin aislamiento en marcos externos (`iframe`).
3. **Inmutabilidad Documental:** Control de versiones público mediante historial de *commits* en Git para auditar cualquier actualización (`dateModified`).
