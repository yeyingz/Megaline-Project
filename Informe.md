# Desarrollo de un Modelo de Machine Learning para la Estrategia de Retención y Migración de Clientes de Megaline
## 1. Resumen Ejecutivo
El **objetivo** principal de este proyecto era **crear un modelo predictivo** para la compañía de telecomunicaciones Megaline. El modelo, basado en el comportamiento de clientes que ya habían migrado, **debía recomendar uno de dos planes de servicio (Smart o Ultra) con una exactitud superior al 75%**.

El análisis comparativo de modelos reveló que un **Bosque Aleatorio optimizado superó a otros candidatos**, como los árboles de decisión y la regresión logística. El **modelo final alcanzó** una exactitud del **80.1%** en datos no vistos, superando el umbral requerido y demostrando su viabilidad para ser implementado en la estrategia de migración de Megaline.

## 2. Metodología
La metodología se centró en un enfoque de tres etapas:

**Exploración y Preprocesamiento de Datos:** Se analizó el conjunto de datos users_behavior.csv para entender las características de comportamiento de los clientes (llamadas, minutos, mensajes, uso de datos) y la distribución de la variable objetivo (is_ultra). Se **observó** que la **clase mayoritaria** correspondía al plan **Smart**, lo que se consideró como una línea de base natural para la evaluación.

**División y Evaluación de Modelos:** Se dividieron los datos en conjuntos de entrenamiento (60%), validación (20%) y prueba (20%). Esta segmentación garantizó una evaluación imparcial del rendimiento del modelo. Se entrenaron y ajustaron **tres modelos principales**:

**Árbol de Decisión:** Se optimizó la profundidad (max_depth), logrando una **exactitud *máxima*** del **78.5%**.

**Bosque Aleatorio:** Se exploraron combinaciones de estimadores y profundidad. El modelo óptimo alcanzó una exactitud del **79.6%** en el conjunto de validación, superando a los otros modelos.

**Regresión Logística:** Sirvió como un modelo de referencia lineal, con un rendimiento más modesto, obteniendo una exactitud del **70.9%**.

**Validación Final y Prueba de Cordura:** El mejor modelo, un Bosque Aleatorio, se evaluó en el conjunto de prueba para obtener su rendimiento final. Además, se realizó una prueba de cordura comparando la exactitud del modelo con un clasificador que siempre predice la clase mayoritaria.

## 3. Resultados y Conclusiones
**Rendimiento del Modelo:** El modelo final de Bosque Aleatorio logró una exactitud del 80.1% en el conjunto de prueba, superando el objetivo del proyecto del **75%**. Esto valida su capacidad para predecir con alta precisión el plan de servicio adecuado para nuevos clientes.

**Significancia de la Prueba de Cordura:** La exactitud del modelo superó con creces la exactitud de un clasificador de línea de base simple, que solo podría alcanzar un rendimiento basado en la distribución de clases (aproximadamente 69%). Esto confirma que el modelo no se basa en una predicción trivial, sino que ha aprendido patrones significativos del comportamiento del cliente.

**Conclusiones Clave:** El **Bosque Aleatorio** demostró ser la herramienta más efectiva para esta tarea de **clasificación**. Su capacidad para manejar las relaciones no lineales entre las características de comportamiento y la variable objetivo lo hizo superior a la Regresión Logística y a modelos de árboles de decisión únicos. La implementación de este modelo puede ofrecer a Megaline una ventaja estratégica en la personalización de su oferta de productos y en la mejora de la satisfacción del cliente.