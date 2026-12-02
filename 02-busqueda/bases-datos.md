# Bases de datos

| Base | Uso | Justificación |
|---|---|---|
| **OpenAlex** | Fuente principal (Q1, Q2 y Q3) | Índice bibliográfico abierto y multidisciplinario (Priem et al., 2022). Integra metadatos de Crossref, PubMed y repositorios institucionales, incluidas revistas latinoamericanas con DOI. Su API permite ejecutar ecuaciones booleanas reproducibles y exportar metadatos y resúmenes. |
| Scopus / Web of Science | No usadas en esta versión | No hubo acceso institucional verificado durante la ejecución. **Pendiente:** si el equipo tiene acceso por la UPT, ejecutar la ecuación Q1 adaptada y actualizar el diagrama PRISMA. |
| Google Scholar | No usado | No permite exportar resultados de forma reproducible; la guía lo considera solo un recurso complementario. |

## Ecuación Q1 adaptada a Scopus (para uso futuro)
```
TITLE-ABS-KEY ( ( "enterprise architecture" OR "IT strategic planning" OR "strategic information systems planning"
OR "IT strategy" OR "business-IT alignment" OR "IT alignment" )
AND ( "public sector" OR government OR "public administration" OR "e-government" OR "digital government" ) )
AND PUBYEAR > 2014 AND PUBYEAR < 2027 AND ( LIMIT-TO ( DOCTYPE , "ar" ) OR LIMIT-TO ( DOCTYPE , "cp" ) )
```
