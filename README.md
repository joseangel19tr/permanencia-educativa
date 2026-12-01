# Índice de prioridad para permanencia educativa

Proyecto final del **Reto BI para México 2026** (Tema 9): abandono escolar, ¿dónde intervenir primero?
Curso de Inteligencia de Negocios, BUAP.

## Pregunta ejecutiva
**¿Qué entidades federativas presentan condiciones que justifican priorizar políticas de permanencia educativa?**
El análisis es **estatal** (32 entidades × 4 niveles educativos). No incluye municipios ni predice qué alumno va a abandonar: ordena entidades para decidir dónde intervenir primero.

## Resultados

### El abandono bajó, pero sigue concentrado
- Abandono escolar 2023/2024: **5.68%**, frente a 8.96% en 2000/2001.
- Cambio vs 2020/2021: **−0.80 pp** (6.49% → 5.68%); vs 2015/2016: **−1.41 pp** (7.10% → 5.68%).
- **Media superior es el nivel crítico: 10.92%** en 2023/2024, casi el doble del promedio general. Es el nivel con más abandono en los 8 ciclos, sin excepción. Ciudad de México es la más alta (14.8%).

### La pobreza sola no explica el abandono
- Correlación abandono–pobreza 2023/2024: **r = 0.28, p = 0.124, no significativa** (n = 32). Ningún nivel educativo es significativo.
- Chiapas tiene la pobreza más alta (74.43%) y un abandono por debajo de la media nacional (5.12%). Por eso el criterio de asignación combina abandono y pobreza, no solo pobreza.

### Dónde intervenir primero: 11 entidades en Prioridad 1
| # | Entidad | Índice de prioridad |
|---|---|---|
| 1 | Veracruz | 83.2 |
| 2 | Oaxaca | 80.8 |
| 3 | Guerrero | 80.2 |
| 4 | Puebla | 76.6 |
| 5 | Michoacán | 73.6 |
| 6 | Chiapas | 72.8 |
| 7 | Campeche | 71.7 |
| 8 | Morelos | 63.4 |
| 9 | Guanajuato | 59.3 |
| 10 | San Luis Potosí | 58.4 |
| 11 | Quintana Roo | 56.8 |

La más baja es Querétaro (12.0), seguida de Nuevo León (14.4).

### Seguimiento: Puebla, no Jalisco
- **Puebla** es la única entidad en Prioridad 1 cuyo abandono sube contra ambas bases (+1.20 pp vs 2020/2021 y +0.07 pp vs 2015/2016). Es el seguimiento prioritario.
- **Jalisco** muestra el mayor aumento contra 2020/2021 (+2.70 pp), pero se concentra en Media superior (+11.7 pp) y es en parte un regreso a niveles normales tras los valores anómalamente bajos de la pandemia (verificado en MIDE Jalisco). Queda en observación, no es intervención.

## Recomendación
Intervenir primero en las 11 entidades en Prioridad 1 (intervención inmediata), empezando por Veracruz, Oaxaca y Guerrero, con el foco en Media superior, y mantener bajo monitoreo cada ciclo a las 10 entidades en Prioridad 2.

## Dashboard y documento
- Dashboard: `dashboard/abandono_escolar.pbix` (Power BI) — 6 tarjetas KPI, mapa, top 10, evolución por nivel, dispersión y tabla de prioridad.
- Documento final: `docs/Sprint 6.docx` — las 22 secciones con el análisis completo.

## Equipo
Scrum Master: Angel Lozano. Integrantes: Iván Flores Reyes, Jose Angel Lozano Cruz, José Gabriel Rojas Pérez, Fernando Vera Chilaca, Naim Martínez Martínez.
Profesora (Product Owner): Josefina Guerrero García.

## Fuentes
- **INEGI**: tasas de abandono por entidad y nivel, 8 ciclos (2000/2001 a 2023/2024).
- **CONEVAL**: pobreza 2020 (microdatos, 315,619 personas); pobreza nacional ponderada 44.46%.
- **SEP**: matrícula, solo como contexto (no entra a los KPIs).
- Verificación externa: **MIDE Jalisco** (indicador JCTT3-008) para el caso de Jalisco.

## Limitaciones
- La pobreza es de 2020 y el abandono de 2023/2024; no se puede analizar la evolución de la pobreza.
- La correlación es entre entidades y no permite inferir causalidad.
- El índice combina abandono y pobreza en partes iguales; cambiar los pesos mueve algunas entidades del top 11 (ver Anexo F del documento).
- No podemos decir por qué bajó el abandono: no tenemos variables de política pública, presupuesto o programas.
