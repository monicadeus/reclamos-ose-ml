# Priorizar el despacho de cuadrillas: reclamos operativos de OSE

Modelos de regresión y clasificación para decidir **qué reclamos de agua priorizar**, con un umbral
de decisión elegido por **costos en dólares** en lugar del 0,5 por defecto.

> Proyecto en equipo del curso **Machine Learning** (Ingeniería en Análisis de Datos e IA,
> Universidad Católica del Uruguay, 2026). Equipo: Sebastián Bascou, Mónica Deus, Valentino Repetto y Matihas Sastre.

## Problema

OSE (la empresa estatal de agua potable de Uruguay) recibe unos 390.000 reclamos operativos por año. Cada reclamo tiene un plazo
comprometido de 72 horas. Priorizar uno que no lo necesitaba cuesta USD 45; no priorizar uno que termina
incumpliendo el plazo cuesta USD 270. **¿Qué reclamos conviene priorizar para minimizar el costo total?**

## Resultados

| Estrategia | Costo por reclamo | Costo anual estimado |
|---|---|---|
| No priorizar ninguno (línea base) | USD 43,49 | USD 17,0 millones |
| Priorizar todos | USD 37,75 | USD 14,7 millones |
| Regresión logística, umbral 0,5 | USD 40,34 | USD 15,7 millones |
| **Regresión logística, umbral por costos (1/7)** | **USD 24,16** | **USD 9,4 millones** |

- **Ahorro estimado de ~USD 7,5 millones al año** frente a la línea base, con un AUC de 0,764 ± 0,026 en validación cruzada.
- **El costo del *leakage*, medido:** si el modelo usa columnas que no existen cuando el reclamo ingresa (datos del cierre y
  de la encuesta de satisfacción), el AUC sube a 0,894. Es una estimación inflada: el flujo honesto, con la misma validación, da 0,764.
- Para planificar la carga de trabajo, la regresión sobre el logaritmo del tiempo baja el error medio de 83,1 h (línea base) a 59,7 h.
- Un árbol de decisión chico produce **reglas aplicables sin sistema** que cuestan apenas USD 2 más por reclamo.

## Qué incluye

El [notebook](notebooks/reclamos_ose.ipynb) sigue 13 secciones:

1. Ingesta, unión y auditoría (faltantes MCAR / MAR / MNAR con contrastes, valores imposibles, duplicados)
2. Preparación dentro de un `Pipeline` / `ColumnTransformer`
3. Línea base con `DummyRegressor` / `DummyClassifier`
4. Regresión sobre el tiempo de resolución (directa y en escala logarítmica)
5. Regularización: Ridge y Lasso con búsqueda del parámetro
6. Clasificación del incumplimiento del plazo
7. Evaluación con validación cruzada estratificada
8. El costo del *leakage*: flujo correcto vs. contaminado
9. Elección del umbral por matriz de costos
10. Comparación de tres familias de modelos (lineal, k vecinos, árbol)
11. Reglas de decisión interpretables
12. Autocrítica del flujo
13. Conclusiones y límites

## Tecnologías

Python · pandas · NumPy · scikit-learn · SciPy · matplotlib / seaborn

## Datos y límites

- `solicitudes_reclamos_operativos_2024.csv`: [datos abiertos de OSE](https://datos.ose.com.uy/dataset/reclamos-operativos).
- `entregas_reclamos_complemento.csv`: tres columnas (distancia, conexiones afectadas y calificación) **construidas por los docentes
  con fines didácticos**. No es público y no se incluye en el repositorio.

Por eso, **ninguna conclusión de este trabajo es un diagnóstico sobre la gestión de OSE**. Los datos no se suben al
repositorio; para reproducirlo hay que colocar ambos CSV en `notebooks/`.

```bash
pip install -r requirements.txt
jupyter notebook notebooks/reclamos_ose.ipynb
```
