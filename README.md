# 📊 Análisis de Desgaste Laboral (Employee Attrition)

Este proyecto aplica técnicas de limpieza de datos, ingeniería de variables y reducción de dimensionalidad para analizar y preparar un conjunto de datos de Recursos Humanos. El objetivo es identificar las variables clave que influyen en la salida de los empleados.

## 📋 Pasos del Proyecto

El análisis se desarrolló siguiendo este flujo de trabajo detallado:

### 1. Preparación y Limpieza Inicial
* **Carga de Datos:** Importación de librerías y lectura del archivo `empleadosRETO.csv`.
* **Depuración de Columnas:** Eliminación de variables con varianza cero o sin valor predictivo:
    * `EmployeeCount`, `EmployeeNumber`, `Over18` y `StandardHours`.

### 2. Ingeniería de Variables (Feature Engineering)
* **Tratamiento de Fechas:** Limpieza de espacios en blanco y conversión de `HiringDate` a formato `datetime`.
* **Cálculo de Antigüedad:** * Extracción del año de contratación (`Year`).
    * Creación de `YearsAtCompany` calculando los años transcurridos hasta el 2018.
* **Limpieza de Distancia:** Procesamiento de `DistanceFromHome` para eliminar el sufijo "km" y convertir la variable a tipo entero.
* **Eliminación de Temporales:** Borrado de columnas auxiliares (`Year`, `HiringDate` y `DistanceFromHome_km`).

### 3. Análisis y Transformación
* **Análisis de Sueldos:** Generación de un frame informativo (`SueldoPromedioDepto`) con el ingreso promedio por departamento.
* **Escalamiento:** Normalización de `MonthlyIncome` a un rango entre 0 y 1 para estandarizar su magnitud.
* **Codificación:** Conversión de todas las variables categóricas (como `BusinessTravel`, `Department`, `JobRole`, etc.) a formato numérico utilizando `LabelEncoder`.

### 4. Selección de Variables y PCA
* **Análisis de Correlación:** Filtrado de variables basándose en una correlación lineal $|r| \geq 0.1$ con respecto a `Attrition`.
* **Reducción de Dimensionalidad:** * Aplicación de **PCA** (Análisis de Componentes Principales).
    * Selección del número mínimo de componentes necesarios para explicar el **80% de la varianza**.
    * Integración de los componentes resultantes (`C0`, `C1`, etc.) al set de datos final.

### 5. Exportación
* Generación del archivo final procesado: `EmpleadosAttritionFinal.csv`.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python 3.x
* **Librerías:** * `Pandas` para manipulación de datos.
    * `Scikit-Learn` para escalado, codificación y PCA.
    * `NumPy` para operaciones matriciales.

## ⚙️ Instrucciones de Uso
1. Clonar el repositorio.
2. Asegurarse de tener el archivo `empleadosRETO.csv` en el directorio raíz.
3. Ejecutar el notebook de Jupyter para replicar el análisis y generar el archivo de salida.
