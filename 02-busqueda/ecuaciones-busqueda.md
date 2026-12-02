# Ecuaciones de búsqueda

**Base de datos:** OpenAlex (API pública, https://api.openalex.org)
**Fecha de ejecución:** 1 de diciembre de 2026, 10:20 (hora de Lima, UTC−5)
**Campo buscado:** título y resumen (`title_and_abstract.search`)
**Filtros comunes:** `publication_year:2015-2026`, `type:article`

## Q1 – Inglés (379 registros)
```
title_and_abstract.search:("enterprise architecture" OR "IT strategic planning"
  OR "strategic information systems planning" OR "information technology strategic planning"
  OR "IT strategy" OR "business-IT alignment" OR "IT alignment")
AND ("public sector" OR government OR "public administration" OR "e-government" OR "digital government"),
publication_year:2015-2026,type:article
```
URL reproducible:
```
https://api.openalex.org/works?filter=title_and_abstract.search:("enterprise architecture" OR "IT strategic planning" OR "strategic information systems planning" OR "information technology strategic planning" OR "IT strategy" OR "business-IT alignment" OR "IT alignment") AND ("public sector" OR government OR "public administration" OR "e-government" OR "digital government"),publication_year:2015-2026,type:article&per_page=200
```

## Q2 – Español (72 registros)
```
title_and_abstract.search:("planeamiento estratégico" OR "planificación estratégica" OR "arquitectura empresarial")
AND ("tecnologías de la información" OR "gobierno digital"),
publication_year:2015-2026,type:article
```

## Q3 – Español, sector público (9 registros)
```
title_and_abstract.search:("arquitectura empresarial" OR "alineamiento estratégico" OR "gobierno de TI")
AND ("sector público" OR "gestión pública"),
publication_year:2015-2026,type:article
```

## Notas
- OpenAlex limita las búsquedas con más de 5 operadores booleanos. Por eso la búsqueda en español se dividió en Q2 y Q3, con 4 y 3 operadores respectivamente.
- Total identificado: 460 registros. Tras eliminar duplicados quedaron 440 registros únicos.
- Los registros originales exportados están en `registros-originales/`, en CSV por consulta y en JSON consolidado.
