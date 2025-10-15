# Práctica 3 - Detección y Clasificación Automática

El objetivo de esta práctica es aprender a **procesar imágenes para detectar objetos**, extraer **características geométricas y de color**, y clasificar automáticamente elementos en nuevas imágenes. La práctica se divide en dos tareas: **detectar monedas y calcular el dinero total** y **clasificar partículas de microplásticos**.

## Autor
[![GitHub](https://img.shields.io/badge/GitHub-Carlos%20Falcón-red?style=flat-square&logo=github)](https://github.com/carlosfc02)

---

## TAREA 1: Detección y clasificación de monedas

**Objetivo:**  
Identificar todas las monedas de una imagen, clasificarlas por valor y calcular el total de dinero.

### Descripción de los pasos realizados

1. **Carga de la imagen y definición de datos**  
   - Se cargó la imagen de monedas y se definieron los diámetros en milímetros, valores y colores predominantes de cada tipo de moneda.  
   - Esto permite identificar correctamente las monedas y calcular el total.

2. **Detección de monedas mediante círculos**  
   - Conversión a escala de grises y aplicación de un suavizado (`medianBlur`) para reducir ruido.  
   - Uso de `HoughCircles` para detectar los círculos que corresponden a las monedas.  

3. **Calibración de escala (píxeles → milímetros)**  
   - Se tomó como referencia una moneda conocida (2€) y se calculó la relación `px/mm`.  
   - Se ajustaron los radios teóricos de todas las monedas para poder clasificarlas correctamente en cualquier imagen.  

4. **Clasificación por color y tamaño**  
   - Conversión de la imagen a HSV para trabajar con color.  
   - Cálculo del color promedio dentro de cada moneda detectada.  
   - Comparación con colores de referencia y combinación con tamaño para identificar el tipo de moneda.  
   - **Justificación:** Algunas monedas tienen tamaños similares, pero distinto color; usar ambos parámetros mejora la precisión.

5. **Cálculo del total y anotación en la imagen**  
   - Se sumaron los valores de todas las monedas detectadas.  
   - Se dibujaron círculos y se añadió el nombre de cada moneda sobre la imagen para mostrar la detección y el total de forma visual.

### Resultados

**Imagenes con anotaciones:**  
<div align="center">
    <img src="./monedas_resultado.png" alt="Demostrador artístico interactivo" width="400">
</div>

<div align="center">
    <img src="./euro_coins_resultado.png" alt="Demostrador artístico interactivo" width="400">
</div>

<div align="center">
    <img src="./monedas_4_resultado.png" alt="Demostrador artístico interactivo" width="400">
</div>

<div align="center">
    <img src="./monedas_5_resultado.png" alt="Demostrador artístico interactivo" width="400">
</div>

---

## TAREA 2: Clasificación de partículas de microplásticos

**Objetivo:**  
Clasificar partículas de microplásticos en fragmentos, pellets y alquitrán, usando características geométricas y de color, y evaluar la clasificación con una matriz de confusión.

### Descripción de los pasos realizados

1. **Carga y recorte de imágenes**  
   - Se cargaron las imágenes de fragmentos, pellets y alquitrán.  
   - Se recortaron zonas problemáticas (bordes y sombras) para evitar falsos positivos.

2. **Conversión a escala de grises y suavizado**  
   - Cada imagen se convirtió a escala de grises.  
   - Aplicación de `GaussianBlur` para reducir ruido y mejorar la segmentación.

3. **Umbralización para segmentar partículas**  
   - Se aplicaron umbrales manuales a fragmentos y pellets, y el método Otsu para alquitrán.  
   - **Justificación:** Separar las partículas del fondo facilita la detección de contornos y reduce errores.

4. **Extracción de características geométricas y de color**  
   Para cada contorno detectado se calcularon:
   - Área y perímetro  
   - Compacidad  
   - Relación ancho/alto del contorno y área del contorno  
   - Ejes de la elipse ajustada y excentricidad  
   - Solidez  
   - Color promedio  
   - Circularidad  

   **Justificación:** Diferenciar fragmentos, pellets y alquitrán según forma, tamaño, compacidad y color.

5. **Clasificación automática de partículas**  
   - Cada contorno se clasificó como fragmento, pellet o alquitrán según reglas basadas en las características.  

6. **Evaluación mediante matriz de confusión**  
   - Se compararon las predicciones con los valores reales para medir precisión, errores y posibles confusiones entre clases.

### Resultados

**Matriz de confusión:**  
<div align="center">
    <img src="./matriz-confusion.png" alt="Matriz de confusión" width="400">
</div>