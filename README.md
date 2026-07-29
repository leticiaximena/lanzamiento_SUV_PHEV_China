# Lanzamiento de SUV PHEV de marca china en México
### Análisis de mercado, competencia y mix de medios a partir de datos de inversión publicitaria y ventas oficiales (INEGI)

---

## Descripción del proyecto

Como ejercicio personal para practicar análisis de datos aplicado a un contexto de negocio real, simulé el research que respaldaría la estrategia de entrada de una marca automotriz nueva al mercado mexicano: una marca china sin presencia previa en México lanza su primer producto, una SUV con motorización PHEV (híbrida enchufable).

## El problema

El mercado mexicano ya tiene fabricantes tradicionales electrificando su oferta y un grupo creciente de marcas chinas ya establecidas. El objetivo del proyecto fue leer ese mercado a partir de datos reales y traducirlo en una recomendación de mix de medios accionable, documentando cada paso del proceso para que fuera auditable de principio a fin.

## Fuentes de datos

| Fuente | Contenido | Volumen |
|---|---|---|
| Inversión en medios publicitarios de la industria automotriz mexicana | Inversión publicitaria mensual por marca, categoría, modelo y canal, 2025–2026 | 509,359 filas crudas |
| INEGI — RAIAVL, ventas EV/PHEV/HEV | Registro histórico de ventas por tecnología electrificada y estado, 2016–2026 | 4,120 filas |
| INEGI — RAIAVL, ventas totales vehículos ligeros | Registro histórico de ventas por marca, modelo, segmento y origen, todos los tipos de motorización, 2016–2026 | 56,283 filas |
| Catálogo de modelos electrificados | Modelos SUV EV/PHEV/HEV vendidos actualmente en México, con marca, año y país de la marca | 115 modelos, 41 marcas |

Las fuentes de INEGI se incorporaron para validar y enriquecer las estimaciones basadas en inversión publicitaria con datos oficiales de venta real — una decisión deliberada para no depender de una sola fuente, aún cuando eso significó más trabajo de reconciliación entre bases con estructuras distintas.

## Flujo de trabajo

El proyecto está dividido en dos notebooks de Google Colab, cada uno con un propósito distinto:

### 1. Python - Limpieza y clasificación

Parte del archivo crudo de inversión en medios (509k filas, 1,025 valores de marca sin normalizar) y lo convierte en una base analizable:
- Reconciliación de 1,025 valores de marca contra un catálogo de 69 fabricantes reales, con alias documentados para las marcas chinas capturadas con nombres inconsistentes.
- Clasificación de motorización (HEV/PHEV/EV) por texto libre, con expresiones regulares delimitadas por palabra completa para evitar falsos positivos.
- Clasificación de categoría SUV, revisada manualmente para excluir vehículos mal etiquetados (ej. vans de carga y de pasajeros capturadas bajo categorías de motorización).
- Normalización de +150 variantes de canal de medios a una taxonomía de ~15 categorías.

Archivo: `limpieza_datos_suv_phev.ipynb`
Enlace a Google Colab: https://colab.research.google.com/drive/104OfodDdC22i_DldDyD4IgNeNzCU-nHW?usp=drive_link

### 2. Python - Interpretación y cruce con fuentes oficiales

Toma la base ya limpia y la cruza con los datos de venta de INEGI para respaldar cada cifra del análisis con una consulta reproducible:
- Panel de calidad de datos (cobertura de marca, de origen, de motorización) antes de cualquier análisis.
- Panorama HEV/PHEV/EV a nivel nacional, con variación interanual calculada contra el mismo corte de meses del año previo (no contra el año completo si el periodo actual está incompleto).
- Serie histórica 2016–2026 de ventas por tecnología electrificada y por segmento de vehículo.
- Ranking competitivo por marca dentro de cada origen (China / Tradicional), con concentración de mercado.
- Comparación semestral de participación por origen, para detectar cambios en la dinámica competitiva.
- Mix de canales de medios por origen, usado como benchmark para la recomendación final.
- Exportación de todas las tablas a un solo libro de Excel, más un resumen de cifras trazable a cada hallazgo.

Archivo: `interpretacion_datos.ipynb`
Enlace a Google Colab: https://colab.research.google.com/drive/1RhQoUkzGWEayuCMleHNlnC4NV5q2s9iV?usp=drive_link

## Hallazgos clave

- El PHEV es la tecnología de mayor crecimiento del segmento electrificado: **+71.2%** en ventas nacionales 2025 vs. 2024, aunque sigue siendo la de menor participación (**9.3%** del total electrificado, frente a 76.4% de HEV y 14.3% de EV).
- En inversión publicitaria de SUV electrificada (ene 2025 – jun 2026, **$705 millones de MXN** analizados), tres marcas tradicionales concentran el **72.1%** de la inversión de su grupo, mientras que una sola marca china, BYD, concentra el **62.8%** del suyo.
- La participación de inversión china sobre el total del segmento cayó de **62.5%** en el primer semestre de 2025 a **47.4%** en el segundo — evidencia de que las marcas tradicionales reaccionaron activamente, no de un mercado dormido.
- El catálogo oficial de modelos (INEGI) confirma **115 modelos SUV electrificados de 41 marcas distintas** ya activos en México — el mercado de referencia contra el que compite el lanzamiento simulado.

## Notas de metodología

Cada supuesto de clasificación quedó documentado dentro de los propios notebooks — por ejemplo, el tratamiento de BYD como marca 100% electrificada (dado que no vende modelos de combustión en México), o la exclusión manual de modelos mal categorizados en el catálogo fuente. El objetivo de dejarlo explícito, en vez de solo mostrar el resultado final, es que cualquier cifra del análisis se pueda rastrear hasta la consulta exacta que la generó.

## Estructura del repositorio

```
├── limpieza_datos_suv_phev.ipynb                 # Notebook 1: limpieza y clasificación
├── interpretacion_datos.ipynb                    # Notebook 2: análisis e interpretación
├── data/
│   ├── suv_electrificado_limpio_mas_inegi.xlsx   # Base de datos conciliada, más datos abiertos del INEGI
└── presentacion_suv_phev.pdf                     # Síntesis ejecutiva del análisis
```

*Nota: el archivo de inversión en medios (input del notebook 1) no se incluye en este repositorio por tratarse de datos de terceros; el proyecto es reproducible con cualquier base de inversión publicitaria que siga una estructura de columnas equivalente.*

## Herramientas utilizadas
`Python` (pandas, numpy) · `Google Colab` · matplotlib / seaborn para visualización · openpyxl para lectura/escritura de Excel · `Google Drive` como almacenamiento de datos y resultados.

## Autora

Leticia Ximena Cruz Rodríguez
[LinkedIn](https://linkedin.com/in/leticia-ximena-cr/)
