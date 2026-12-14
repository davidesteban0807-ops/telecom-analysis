# telecom-analysis
# ConnectaTel: análisis de comportamiento de clientes

Análisis del uso real de llamadas y mensajes de 4.000 clientes de ConnectaTel en México y Colombia, para identificar patrones de uso, detectar comportamientos atípicos y encontrar segmentos con necesidades distintas que permitan replantear la oferta de planes.

## Contexto

ConnectaTel vende planes móviles con minutos, mensajes y datos incluidos. El equipo de datos debía responder cuatro preguntas antes de tocar la oferta comercial:

1. ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
2. ¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
3. ¿Cómo varía el uso según la edad y el tipo de plan contratado?
4. ¿Qué patrones pueden ayudar a diseñar mejores planes y mejorar la satisfacción del cliente?

## Datos

| Archivo | Contenido | Filas |
|---|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos y GB incluidos, costo por excedente | 2 |
| `users_latam.csv` | Datos del cliente: edad, ciudad, fecha de registro, plan | 4.000 |
| `usage.csv` | Detalle de uso: llamadas (duración) y mensajes (longitud) | 40.000 |

El uso cubre de enero a junio de 2024.

## Estructura del repositorio

```
.
├── S7 Version-Estudiante-Project-ConnectaTel.ipynb  Notebook con el análisis completo
└── README.md                    Este archivo
```

## Metodología

El notebook sigue este recorrido:

1. **Carga y exploración inicial** de las tres fuentes.
2. **Calidad de datos:** revisión de nulos, valores centinela y fechas imposibles.
3. **Limpieza:** tratamiento de centinelas, nulos y diagnóstico de valores faltantes MAR.
4. **Perfil por cliente:** agregado de uso por usuario y resumen estadístico.
5. **Distribuciones:** histogramas y boxplots con límites por rango intercuartílico.
6. **Segmentación:** grupos por nivel de uso y por edad, con sus visualizaciones.
7. **Insight ejecutivo** para stakeholders.

## Hallazgos principales

- **Calidad de datos:** 565 clientes (14.12%) sin ciudad, 55 edades con centinela -999 (1.38%) reemplazadas por la mediana, y `churn_date` inutilizable con 88.35% de nulos y el resto en notación científica.
- **Valores atípicos:** no hay valores imposibles. Las colas de mensajes (46 usuarios por encima de 11.5), llamadas (30 por encima de 10.5) y minutos (109 por encima de 61.87) son consumo alto real, no errores de registro, así que se mantienen.
- **Segmentos por edad:** la base es adulta. 50.45% adultos (30-59), 30.55% adultos mayores (60+) y 19.00% jóvenes (menos de 30).
- **Segmentos por uso:** 73.58% en uso medio, 19.48% en bajo uso y solo 6.95% en alto uso.
- **Ni la edad ni el plan explican el consumo:** los tres grupos de edad promedian lo mismo, y Básico y Premium se diferencian solo en minutos, con un 5% más en Premium.
- **Nadie se acerca a su límite:** el cliente más intenso consume 155.69 minutos y 17 mensajes en seis meses, mientras el Básico incluye 100 minutos y 100 mensajes al mes.

## Limitaciones

- `churn_date` no es utilizable, así que no se puede medir la tasa de baja ni relacionar el desajuste entre plan y uso con la cancelación.
- Los datos no incluyen consumo de datos móviles, por lo que la parte de GB de los planes queda fuera de la comparación.

## Cómo reproducirlo

El notebook se puede leer directamente en GitHub, con sus gráficas y resultados.

Para ejecutarlo:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Descarga los tres archivos CSV del módulo del sprint, colócalos en la raíz del proyecto y ejecuta las celdas del notebook en orden.

También se puede abrir en Google Colab desde file y luego Open Notebook, en la pestaña de GitHub, buscando este repositorio.

## Autor

David Esteban Contreras
