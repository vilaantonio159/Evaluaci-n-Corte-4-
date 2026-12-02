# Análisis de Opiniones Estudiantiles mediante Procesamiento de Lenguaje Natural (PLN)

Este proyecto procesa y analiza los comentarios abiertos de encuestas universitarias (`dataset_opiniones.csv`) correspondientes a las áreas de Docencia, Plataforma Virtual, Infraestructura, Biblioteca y Atención Administrativa.

## Estructura del Repositorio
* `dataset_opiniones.csv`: Conjunto de datos con los comentarios de referencia y sus polaridades.
* `analisis_pln.ipynb`: Cuaderno de Jupyter con todo el flujo ejecutado (exploración, limpieza/lematización, extracción TF-IDF y análisis de sentimiento basado en reglas/léxico).
* `requirements.txt`: Lista de dependencias necesarias para ejecutar el proyecto.
* `top15_negativos_tfidf.png`: Gráfico de barras con los 15 términos y bigramas más relevantes en comentarios negativos.
* `comparacion_areas_tfidf.png`: Gráfico comparativo de términos principales por cada área universitaria.

## Instrucciones de Ejecución
1. Clonar este repositorio o abrirlo directamente en **GitHub Codespaces**.
2. Instalar las dependencias necesarias ejecutando en la terminal:
   ```bash
   pip install -r requirements.txt
   python -m spacy download es_core_news_sm