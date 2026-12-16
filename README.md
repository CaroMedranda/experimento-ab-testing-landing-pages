# Experimento A/B: Análisis de conversión y gasto en páginas de aterrizaje

## 📌 Descripción del proyecto

Este proyecto analiza los resultados de un experimento A/B realizado para comparar el rendimiento de dos versiones de una página de aterrizaje (Landing Page A y Landing Page B).

Mediante técnicas de análisis exploratorio y pruebas estadísticas, se busca identificar cuál de las dos versiones genera una mayor tasa de conversión y un mayor gasto promedio por comprador, con el propósito de proporcionar recomendaciones que apoyen la toma de decisiones del negocio.

## 🎯 Objetivo del proyecto

Evaluar el desempeño de las páginas A y B para determinar cuál genera mejores resultados comerciales, analizando el comportamiento de los usuarios, las fuentes de tráfico y el tipo de usuario.

## 📊 Dataset

El conjunto de datos contiene **40.000 registros y 9 variables**, relacionadas con el comportamiento de los usuarios durante el experimento.

Principales variables:

- `user_id`: identificador del usuario.
- `date`: fecha de interacción.
- `landing`: versión de la página asignada (A o B).
- `region`: región del usuario.
- `dispositivo`: dispositivo utilizado.
- `traffic_source`: fuente de tráfico.
- `user_type`: tipo de usuario (nuevo o recurrente).
- `converted`: indicador de conversión (0 = No, 1 = Sí).
- `gasto`: importe gastado por el usuario.

## 🛠️ Herramientas y tecnologías

- **Python:** lenguaje utilizado para el análisis.
- **Pandas y NumPy:** manipulación y análisis de datos.
- **Matplotlib y Seaborn:** visualización de datos.
- **SciPy:** aplicación de pruebas estadísticas.
- **Statsmodels:** pruebas de comparación de proporciones.
- **Jupyter Notebook:** desarrollo y documentación del análisis.

## 🔍 Metodología de análisis

El proyecto se desarrolló mediante las siguientes etapas:

1. **Exploración y preparación de datos:** revisión de dimensiones, tipos de datos, valores ausentes y distribución de variables.
2. **Análisis descriptivo:** evaluación del comportamiento general del gasto y las conversiones.
3. **Comparación del gasto promedio:** aplicación de la prueba de Levene y la prueba t de Welch para comparar el gasto promedio de los compradores de ambas páginas.
4. **Comparación de tasas de conversión:** aplicación de una prueba Z para proporciones.
5. **Segmentación por fuente de tráfico:** aplicación de la prueba chi-cuadrado para evaluar la asociación entre el canal de adquisición y la conversión.
6. **Segmentación por tipo de usuario:** aplicación de la prueba chi-cuadrado para analizar la relación entre usuarios nuevos o recurrentes y la conversión.
7. **Interpretación y recomendaciones:** elaboración de conclusiones orientadas a la toma de decisiones del negocio.

## 📈 Principales resultados

### 1. Comparación de páginas A y B

| Indicador | Página A | Página B |
|---|---:|---:|
| Usuarios | 19.982 | 20.018 |
| Usuarios convertidos | 2.512 | 3.194 |
| Tasa de conversión | 12,57% | 15,96% |
| Gasto promedio por comprador | $61,09 | $68,75 |

La página B obtuvo mejores resultados en ambos indicadores:

- Una tasa de conversión superior en aproximadamente 3,38 puntos porcentuales.
- Un gasto promedio por comprador aproximadamente 12,55% superior al de la página A.

Las diferencias fueron estadísticamente significativas (p < 0,05).

### 2. Fuente de tráfico y conversión

| Fuente de tráfico | Tasa de conversión |
|---|---:|
| Email | 14,99% |
| Ads | 14,74% |
| Referral | 13,88% |
| Organic | 13,79% |

La prueba chi-cuadrado identificó una asociación estadísticamente significativa entre la fuente de tráfico y la conversión (p = 0,034). Sin embargo, el tamaño del efecto fue muy débil (V de Cramér ≈ 0,015).

Email y Ads presentaron las mayores tasas de conversión, mientras que Organic generó el mayor número absoluto de compradores.

**Distribución de conversiones por fuente de tráfico:**

![Fuente de tráfico y conversión: valores absolutos](images/traffic_source.png)

**Tasas de conversión por fuente de tráfico:**

![Fuente de tráfico y conversión: proporciones](images/traffic_source_p.png)

### 3. Tipo de usuario y conversión

| Tipo de usuario | Tasa de conversión |
|---|---:|
| Nuevo | 14,36% |
| Recurrente | 14,09% |

La prueba chi-cuadrado no encontró evidencia estadística suficiente de asociación entre el tipo de usuario y la conversión (p = 0,474).

Esto indica que ambos grupos presentan comportamientos de conversión similares.

**Distribución de conversiones por tipo de usuario:**

![Tipo de usuario y conversión: valores absolutos](images/user_type.png)

**Tasas de conversión por tipo de usuario:**

![Tipo de usuario y conversión: proporciones](images/user_type_p.png)

## 💡 Recomendaciones de negocio

1. **Implementar la página B:** sus resultados muestran una mayor tasa de conversión y un mayor gasto promedio por comprador, lo que la convierte en la alternativa más favorable según los indicadores evaluados.
2. **Optimizar las estrategias de adquisición:** fortalecer el seguimiento de los canales Email y Ads, evaluar sus costos de adquisición y mantener el posicionamiento orgánico para aprovechar su volumen de visitantes y compradores.

## 📝 Conclusión

El experimento A/B permitió identificar que la página B presenta un mejor desempeño que la página A en términos de conversión y gasto promedio por comprador.

Asimismo, el análisis de segmentación mostró diferencias en el comportamiento según la fuente de tráfico, aunque con una asociación muy débil, mientras que el tipo de usuario no presentó una asociación estadísticamente significativa con la conversión.

Los resultados proporcionan información útil para orientar las decisiones comerciales y optimizar las estrategias de adquisición y conversión de clientes.

## 📁 Estructura del repositorio

```text
experimento-ab-testing-landing-pages/
│
├── datos/
│   └── landing_experiment.csv
│
├── images/
│   ├── traffic_source.png
│   ├── traffic_source_p.png
│   ├── user_type.png
│   └── user_type_p.png
│
├── notebooks/
│   └── Notebook del proyecto
│
└── README.md
```

## 🎓 Créditos

Proyecto académico proporcionado por **TripleTen**, desarrollado como parte del proceso de formación en análisis de datos.

El análisis, la exploración de datos, las visualizaciones, las pruebas estadísticas y las interpretaciones forman parte del trabajo práctico realizado durante la formación.
