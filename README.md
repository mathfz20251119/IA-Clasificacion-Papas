
# 🥔 Clasificación de variedades de papa mediante IA

## Universidad de Lima
**Facultad de Ingeniería**  
**Curso:** Inteligencia Artificial Aplicada  
**Periodo:** 2026-2  
**Profesor:** Hugo Maximiliano Rodriguez Castillo

### Integrantes
- Fernandez Zapata Matheus Gian
- Saravia Huamantica Williams
- Torres Zegarra Rodrigo Alonso

### Video del proyecto en funcionamiento: https://youtu.be/YxzdyAzQDSk

## 1. Descripción del proyecto

Sistema de clasificación de variedades de papa mediante inteligencia artificial y visión por computadora. El prototipo permite analizar fotografías y mostrar la variedad estimada junto con su porcentaje de confianza.

El proyecto contribuye al ODS 9: Industria, innovación e infraestructura.

## 2. Variedades estudiadas

- Amarilla del Centro (Class 0)
- Huamantanga (Class 1)
- Peruanita (Class 3)

La correspondencia entre los nombres varietales y los códigos originales es provisional.

## 3. Base de datos

Se utilizaron imágenes procedentes del Centro Internacional de la Papa (CIP).

- 600 imágenes procesadas.
- 480 imágenes de entrenamiento.
- 120 imágenes de prueba.
- 3 clases de clasificación.

Dataset original:
https://doi.org/10.21223/XML1NC

## 4. Parámetros de entrenamiento

| Parámetro | Valor |
|---|---:|
| Epochs | 50 |
| Batch Size | 16 |
| Learning Rate | 0.001 |
| Resolución de entrada | 224 x 224 |

El modelo fue entrenado mediante Google Teachable Machine.

## 5. Resultados experimentales

| Indicador | Resultado |
|---|---:|
| Imágenes evaluadas | 120 |
| Aciertos | 96 |
| Errores | 24 |
| Exactitud | 80.00 % |
| Precisión macro | 80.43 % |
| Sensibilidad macro | 80.00 % |
| F1 Score macro | 79.99 % |

## 6. Tecnologías utilizadas

- Google Teachable Machine
- Python
- PyTorch
- NumPy
- Pillow
- Tkinter
- OpenCV
- HTML, CSS y JavaScript
- Visual Studio Code
- Miro
- Microsoft Excel

## 7. Estructura del repositorio

- Base de datos: imágenes y etiquetas.
- Modelo Entrenado: modelo exportado.
- Aplicaciones y codigo fuente: aplicaciones HTML y Python.
- Resultados experimentales: resultados CSV y gráficos.
- Evidencias y workflow: capturas y flujo de trabajo.

## 8. Instrucciones de ejecución

### Versión HTML

1. Descargar el archivo HTML.
2. Abrirlo en Google Chrome o Microsoft Edge.
3. Seleccionar una fotografía.
4. Visualizar el resultado de clasificación.

### Versión Python

1. Descargar y descomprimir Papas_IA_Python.zip.
2. Abrir la carpeta en Visual Studio Code.
3. Instalar las dependencias:

    python -m pip install -r requirements.txt

4. Ejecutar la aplicación:

    python app.py

5. Seleccionar una fotografía para clasificarla.

## 9. Limitaciones y trabajos futuros

- El modelo reconoce únicamente tres clases.
- La iluminación, el fondo y el ángulo pueden afectar las predicciones.
- La validación mediante captura directa con cámara está pendiente.
- Se propone ampliar la base de datos y confirmar las etiquetas varietales.

## 10. Uso de inteligencia artificial — Vibe Coding

Se utilizó ChatGPT (OpenAI) como herramienta de asistencia para el procesamiento de imágenes, la generación y adaptación del código fuente, el desarrollo de las aplicaciones HTML y Python, y la evaluación automatizada del modelo.

El grupo realizó el entrenamiento del modelo, la ejecución de las aplicaciones y las pruebas de funcionamiento.

## 11. Fuente de datos

Centro Internacional de la Papa (CIP).
Dataset for: Image recognition for native potatoes (2023).

https://doi.org/10.21223/XML1NC

Proyecto académico — Universidad de Lima, 2026.
