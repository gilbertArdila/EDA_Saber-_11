# 📊 Análisis Estadístico y Modelado Predictivo: Resultados Saber 11 (2019-2)

Este repositorio contiene el análisis exploratorio de datos (EDA), pruebas de hipótesis (frecuentistas y bayesianas) y un modelo de regresión lineal múltiple sobre los resultados de las pruebas **Saber 11 (periodo 2019-2)** en Colombia. 

El estudio se enfoca en comprender los factores socioeconómicos, tecnológicos e institucionales que inciden en el desempeño académico (`PUNT_GLOBAL`), con especial énfasis en instituciones educativas de carácter **No Oficial** ubicadas en **Bogotá D.C.** y **Cali**.

---

## 🎯 Objetivos y Preguntas de Investigación

El proyecto aborda cuatro preguntas principales mediante rigor estadístico:

1. **Brechas Regionales:** ¿Existen diferencias significativas en el desempeño global de los colegios privados (*No Oficiales*) entre Bogotá D.C. y Cali?
2. **Impacto Tecnológico:** ¿Influye la tenencia de computador en el hogar (`FAMI_TIENECOMPUTADOR`) en el puntaje global dentro del sector privado de ambas ciudades?
3. **Capital Cultural y Socioeconómico:** ¿Cómo se relaciona el nivel educativo alcanzado por la madre (`FAMI_EDUCACIONMADRE`) con el rendimiento académico en este mismo segmento?
4. **Modelado Predictivo:** ¿En qué medida variables clave como el puntaje de matemáticas, el estrato socioeconómico, el acceso a internet y la jornada escolar explican la variabilidad del puntaje global?

---

## 📁 Estructura del Repositorio

```text
├── data/                                                  # (Opcional/Ignorado si excede límite de GitHub) Dataset Saber 11 2019-2
├── notebooks/
│   └── Analisis_Saber_11.ipynb                            # Cuaderno de Jupyter con limpieza, EDA, visualizaciones y pruebas estadísticas
├── docs/
│   └── Informe_Tecnico_Saber_11_Analisis_y_Regresion_2.docx # Documento técnico formal con metodología, hallazgos y conclusiones
├── README.md                                              # Documentación principal del proyecto
└── requirements.txt                                       # Dependencias de Python necesarias para reproducir el análisis
```

---

## 🛠️ Metodología y Herramientas Utilizadas

* **Lenguaje:** Python 3.x
* **Manipulación y Análisis de Datos:** `pandas`, `numpy`
* **Visualización:** `matplotlib`, `seaborn`
* **Estadística y Modelado:** `scipy.stats`, `statsmodels`, `pingouin` (para factores de Bayes y pruebas no paramétricas)

### Flujo de Trabajo:
1. **Preprocesamiento y Limpieza:** Filtrado de registros válidos, tratamiento de valores atípicos/nulos y recodificación de variables categóricas ordinales.
2. **Análisis Exploratorio (EDA):** Estadísticos descriptivos, tablas de frecuencia (Regla de Sturges), histogramas, diagramas de caja (boxplots) y análisis de asimetría/curtosis.
3. **Contrastes de Hipótesis:** 
   * Verificación de supuestos de normalidad (Shapiro-Wilk / Kolmogorov-Smirnov) y homocedasticidad (Levene).
   * Aplicación de pruebas no paramétricas (**U de Mann-Whitney**, **Kruskal-Wallis**) y enfoque **Bayesiano** ($BF_{10}$) para cuantificar la evidencia a favor de las hipótesis alternativas.
4. **Regresión Lineal Múltiple (OLS):** Estimación de parámetros, evaluación de bondad de ajuste ($R^2$, $R^2$ ajustado) y diagnóstico de supuestos sobre los residuales.

---

## 💡 Principales Hallazgos

* **Diferencias entre Ciudades:** Se evidencia una brecha estadísticamente significativa en el puntaje global de los colegios no oficiales entre Bogotá D.C. y Cali, respaldada tanto por pruebas no paramétricas como por factores de Bayes concluyentes.
* **Brecha Digital:** Contar con un computador en el hogar representa una ventaja significativa en el puntaje global, incluso dentro del segmento de educación privada.
* **Educación Materna:** Existe una correlación positiva clara entre el nivel de formación académica de la madre y los resultados obtenidos por los estudiantes.
* **Capacidad Explicativa del Modelo:** El modelo de regresión múltiple demuestra el alto peso de las competencias cuantitativas junto con las condiciones estructurales del hogar en la predicción del puntaje global.

---

## 🚀 Cómo Ejecutar este Proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/analisis-saber-11.git
   cd analisis-saber-11
   ```

2. **Crear un entorno virtual e instalar dependencias:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   pip install pandas numpy matplotlib seaborn scipy statsmodels pingouin jupyter
   ```

3. **Abrir el Notebook:**
   ```bash
   jupyter notebook
   ```
   *(Nota: Asegúrate de descargar el dataset oficial del ICFES para el periodo 2019-2 y ubicarlo en la ruta configurada dentro del notebook).*

---

## 📄 Licencia y Créditos

* **Fuente de Datos:** Instituto Colombiano para la Evaluación de la Educación (ICFES) - Datos Abiertos.
* Este proyecto fue desarrollado con fines académicos y de investigación estadística.