# Verificación de la selección y del flujo PRISMA | Pacompía

**Fecha de comprobación** 3 de diciembre de 2026  
**Revisor humano 2** Abel Fernando Pacompía Ortiz  
**Estado** Cotejo documental asistido por IA. Verificación independiente y firma del revisor pendientes.

## Alcance y fuentes

Se cotejaron los recuentos, identificadores y motivos registrados en los archivos locales del proyecto. Para evaluar cada decisión de elegibilidad, el [protocolo](../01-protocolo/criterios-seleccion.md) pide que dos integrantes verifiquen las decisiones de forma independiente y resuelvan sus discrepancias por consenso. Esta bitácora documenta el cotejo entre archivos. La evaluación de cada estudio a partir de su fuente queda pendiente.

- [Exportaciones de OpenAlex](../02-busqueda/) y [matriz de selección](../03-seleccion/matriz-seleccion.xlsx).
- [Registro de duplicados](../03-seleccion/duplicados/duplicados.csv), [motivos de exclusión](../03-seleccion/motivos-exclusion.xlsx) y [matriz de extracción y MMAT](../04-extraccion/matriz-extraccion.xlsx).
- [Manuscrito](../06-manuscrito/articulo-final.docx), §3.1 y Figura 1, y [checklist PRISMA](../07-prisma/checklist-prisma-2020.md).

## Cruce de recuentos

| Etapa | Registros o informes | Evidencia |
| --- | ---: | --- |
| Identificados | 460 | Q1 aportó 379, Q2 aportó 72 y Q3 aportó 9. Los 460 IDs de registro de los CSV coinciden con la matriz y los identificadores de OpenAlex coinciden entre los CSV y el JSON consolidado. |
| Duplicados eliminados antes del cribado | 20 | Los 20 pares de IDs coinciden entre el CSV de duplicados y la matriz. Cada par apunta a un registro conservado. |
| Cribados por título y resumen | 440 | 396 excluidos y 44 informes buscados a texto completo. |
| Informes no recuperados | 28 | 13 sin acceso abierto al texto completo y 15 con problemas de descarga. |
| Informes evaluados a texto completo | 16 | 2 excluidos y 14 incluidos. |
| Estudios incluidos en la síntesis | 14 | Los mismos 14 IDs aparecen en selección, extracción y MMAT. |

Los totales coinciden con §3.1 y la Figura 1 del manuscrito. También coinciden los 426 registros de `motivos-exclusion.xlsx` con los IDs, las fases y los códigos de la matriz de selección. El total comprende 396 exclusiones en título y resumen, 2 exclusiones a texto completo y 28 informes no recuperados (`NR`). Las dos exclusiones a texto completo son `OA097` (`E9`, método o datos insuficientes) y `ES1-032` (`E6`, trabajo conceptual).

## Observaciones para el revisor 2

1. **Exclusiones por idioma (`E4`).** De 103 registros con `E4`, 37 están etiquetados como `en` tanto en el CSV como en la matriz. El detalle registrado indica que el título no está en español ni en inglés. El protocolo aplica el criterio al texto completo, así que conviene confirmar el idioma en la página editorial o en el documento antes de cerrar estos casos. La etiqueta de OpenAlex y el idioma del título, por sí solos, no resuelven la discrepancia.

   **IDs para comprobar**  
   `OA129`, `OA135`, `OA158`, `OA162`, `OA166`, `OA172`, `OA177`, `OA180`, `OA181`, `OA182`, `OA186`, `OA228`, `OA233`, `OA248`, `OA250`, `OA253`, `OA257`, `OA266`, `OA268`, `OA270`, `OA271`, `OA272`, `OA276`, `OA277`, `OA278`, `OA281`, `OA282`, `OA296`, `OA299`, `OA300`, `OA302`, `OA308`, `OA318`, `OA327`, `OA332`, `OA333`, `OA336`.

2. **Registro de la segunda revisión.** La hoja `Matriz de selección` termina en `decision_final` y carece de un campo para el segundo revisor. La columna `Verificado por revisor humano 2` sí existe en `Riesgo de sesgo (MMAT)` y sus 14 celdas están vacías. Registrar la decisión, el motivo y el consenso cuando corresponda. La marca en MMAT corresponde a la evaluación metodológica.
3. **Documentación PRISMA.** El checklist local está vacío. Completarlo con las secciones o páginas que sustentan cada ítem. Alinear §2.9 y §4.3 con el estado real de la verificación humana antes del envío.

**Validación humana pendiente.** Abel Pacompía debe registrar la fecha y las decisiones verificadas en la matriz. Si cambia una decisión tras el consenso, actualizar los motivos de exclusión y el flujo PRISMA cuando corresponda.
