# decisions.md — TP Churn de Clientes

Memoria del proyecto. Cada decisión que costó más de 5 minutos pensar va acá. Se consulta en la defensa oral.

---

## Decisión — Definición operativa de churn
1. **Qué decidí:** Uso la etiqueta `Churn` provista en el dataset (1 = se fue, 0 = activo) como variable objetivo, sin redefinirla.
2. **Por qué:** El target ya viene etiquetado por la cátedra. Redefinir churn por comportamiento (ej. días sin comprar) metería una decisión no pedida y rompería la comparabilidad con la consigna. Además no tengo el horizonte temporal real de los datos para definir una regla propia con criterio.
3. **Alternativas que descarté:** Construir mi propia regla de churn a partir de `DaySinceLastOrder`. Descartada porque el target ya está dado.
4. **Consecuencias:** Acepto la definición de la cátedra. En la defensa lo menciono como limitación: en un caso real, *definir* el churn sería parte del trabajo, no un dato dado.

---

## Decisión — Estructura del repositorio
1. **Qué decidí:** `data/raw/` (intocable), `data/processed/`, `notebooks/`, `reports/`, `src/`, más `decisions.md`, `README.md` y `requirements.txt`.
2. **Por qué:** Separar datos crudos de procesados evita corromper la fuente; separar notebooks de reports mantiene el análisis reproducible y la comunicación aparte. Es la estructura estándar de un proyecto de DS.
3. **Alternativas que descarté:** Todo en un único notebook en la raíz. Descartada: no escala, no es reproducible, mezcla datos con código.
4. **Consecuencias:** Cualquiera que clone el repo entiende dónde está cada cosa.

---

## Decisión — Reproducibilidad (random_state)
1. **Qué decidí:** Fijar `random_state=42` en todo paso con azar (splits, modelos) desde el inicio.
2. **Por qué:** Que el experimento sea reproducible: cualquiera que lo corra en cualquier máquina obtiene el mismo resultado.
3. **Alternativas que descarté:** Dejar el azar libre. Descartada: resultados no replicables, imposibles de defender.
4. **Consecuencias:** Resultados estables entre corridas. Ojo: un solo seed puede dar una foto optimista o pesimista por suerte; por eso en la Semana 3 uso validación cruzada (k=5) para no depender de una sola partición.

---

## Decisión — Manejo de nulos: declarado, NO ejecutado en Semana 1
1. **Qué decidí:** NO imputar ni tocar todavía las 7 columnas con NaN (`Tenure`, `WarehouseToHome`, `HourSpendOnApp`, `OrderAmountHikeFromlastYear`, `CouponUsed`, `OrderCount`, `DaySinceLastOrder`). Solo dejo documentado que existen.
2. **Por qué:** La consigna exige hacer el train/test split ANTES de limpiar o imputar, para no filtrar información del test hacia el train (leakage). Imputar ahora sería un error de método.
3. **Alternativas que descarté:** Imputar media/mediana ahora para "dejar el dataset limpio". Descartada: causa leakage si se hace antes del split.
4. **Consecuencias:** El dataset queda con NaN hasta la etapa de modelado. La estrategia de imputación se decide y documenta recién después del split (Semana 2/3).

---

<!-- Próximas entradas (a completar en Semana 2 y 3):
- Hipótesis priorizadas y tests estadísticos usados
- Parámetros del split (test_size, stratify)
- Variables con riesgo de leakage (revisar Complain)
- Métrica elegida y por qué (Recall vs Precision vs PR-AUC)
- Modelo elegido y umbral de decisión
-->
