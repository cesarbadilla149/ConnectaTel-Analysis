# ConnectaTel-Analysis
# 📊 ConnectaTel – Análisis y segmentación de clientes

## 🎯 Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta el año 2024.

El proyecto busca identificar patrones de consumo, detectar valores atípicos y segmentar a los clientes según su edad y nivel de uso, con el propósito de generar recomendaciones que permitan mejorar la oferta comercial, la fidelización de clientes y la toma de decisiones estratégicas.

## 📁 Datasets utilizados

Para el desarrollo del proyecto se utilizaron tres conjuntos de datos:

| Dataset | Descripción | Registros originales |
|---|---|---:|
| `plans.csv` | Información sobre los planes disponibles, precios, minutos, mensajes y datos móviles incluidos. | 2 |
| `users_latam.csv` | Información demográfica de los clientes, edad, ciudad, plan contratado y fechas de registro y cancelación. | 4.000 |
| `usage.csv` | Registros de uso de los servicios de telecomunicaciones, incluyendo llamadas, duración y mensajes. | 40.000 |

## 🛠️ Tecnologías y herramientas utilizadas

- **Python:** lenguaje de programación.
- **Pandas:** manipulación, limpieza y análisis de datos.
- **NumPy:** operaciones y segmentación de clientes.
- **Matplotlib:** visualización de datos.
- **Seaborn:** visualización estadística.
- **Jupyter Notebook / Google Colab:** entorno de desarrollo.
- **GitHub:** documentación y control de versiones.

## 🔎 Etapas del análisis

### 1. Carga y exploración de datos
- Importación de librerías y archivos CSV.
- Exploración de la estructura de los datasets.
- Identificación de dimensiones y tipos de datos.

### 2. Evaluación de la calidad de los datos
- Identificación y cuantificación de valores nulos.
- Detección de valores inválidos y sentinels.
- Revisión de fechas inconsistentes.

### 3. Limpieza y preparación de los datos
- Tratamiento de valores faltantes.
- Corrección de edades inválidas mediante la mediana.
- Estandarización de fechas.
- Evaluación de valores nulos según el tipo de servicio.

### 4. Análisis estadístico
- Agrupación de registros de consumo por usuario.
- Cálculo de la cantidad de mensajes, llamadas y minutos de llamada.
- Integración de información demográfica y de consumo.
- Análisis de estadísticas descriptivas.

### 5. Visualización y detección de outliers
- Elaboración de histogramas para analizar distribuciones.
- Comparación de patrones de consumo entre los planes Básico y Premium.
- Elaboración de boxplots.
- Identificación de valores atípicos mediante el método IQR (rango intercuartílico).

### 6. Segmentación de clientes
Clasificación de los usuarios según dos criterios:

**Nivel de uso:**
- Bajo uso.
- Uso medio.
- Alto uso.

**Grupo de edad:**
- Joven.
- Adulto.
- Adulto Mayor.

### 7. Análisis ejecutivo
- Interpretación de los resultados obtenidos.
- Identificación de oportunidades comerciales.
- Elaboración de recomendaciones para mejorar la oferta de planes y las estrategias de fidelización.

## 📈 Principales hallazgos

- Los usuarios de los planes Básico y Premium presentan patrones de consumo visualmente similares.
- La distribución de edades es relativamente uniforme.
- Las variables de consumo presentan distribuciones sesgadas hacia la derecha.
- Se identificaron valores atípicos en la cantidad de mensajes, llamadas y minutos de llamada.
- Los clientes de alto consumo representan una potencial oportunidad comercial.
- Existe una oportunidad de evaluar planes más flexibles y personalizados según las necesidades de los usuarios.

## 🚀 Cómo ejecutar el proyecto

El proyecto puede ejecutarse en Google Colab o Jupyter Notebook.

### Opción 1: Google Colab

1. Descargar el archivo `.ipynb` disponible en este repositorio.
2. Ingresar a [Google Colab](https://colab.research.google.com/).
3. Seleccionar la opción **Subir notebook**.
4. Cargar el notebook descargado.
5. Subir los tres archivos CSV al entorno de trabajo.
6. Ajustar las rutas de los archivos en las celdas de carga de datos.
7. Ejecutar todas las celdas en orden.

### Opción 2: Jupyter Notebook

1. Descargar o clonar este repositorio.
2. Tener Python instalado.
3. Instalar las librerías necesarias mediante el siguiente comando:

`pip install pandas numpy matplotlib seaborn notebook`

4. Abrir Jupyter Notebook mediante el comando:

`jupyter notebook`

5. Abrir el archivo `.ipynb`.
6. Verificar las rutas de los datasets y ejecutar todas las celdas.

## 🔄 Guía de reproducción

Para reproducir correctamente el análisis:

1. Utilizar los tres datasets originales.
2. Verificar que las rutas de los archivos CSV sean correctas.
3. Ejecutar las celdas del notebook de forma secuencial, desde la carga de datos hasta la segmentación de clientes.
4. Revisar las tablas, estadísticas y visualizaciones generadas.
5. Consultar el análisis ejecutivo al final del notebook.

## 💡 Conclusiones

El análisis permitió identificar diferentes perfiles de clientes y comprender sus patrones de consumo.

Los resultados sugieren que ConnectaTel podría beneficiarse de una oferta comercial más flexible, basada en las necesidades reales de sus usuarios.

Asimismo, se recomienda complementar este análisis con información sobre consumo de datos móviles, ingresos, rentabilidad y cancelación de servicios para fortalecer la toma de decisiones estratégicas.

## 🎓 Contexto académico

Proyecto desarrollado como parte del programa de Data Analytics de TripleTen, orientado a la aplicación práctica de técnicas de limpieza, análisis exploratorio, estadística descriptiva, visualización y segmentación de datos.
