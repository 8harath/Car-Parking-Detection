# 🚗 Sistema Avanzado de Detección de Espacios de Estacionamiento

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.5%2B-green.svg)](https://opencv.org/)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Latest-orange.svg)](https://github.com/ultralytics/ultralytics)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Un sistema inteligente de detección de espacios de estacionamiento impulsado por visión artificial y aprendizaje profundo**

[Características](#-características) •
[Inicio Rápido](#-inicio-rápido) •
[Para Estudiantes](#-para-estudiantes--uso-académico) •
[Cómo Funciona](#-cómo-funciona) •
[Contribuir](#-contribuir)

</div>

---

## 🎓 ¿Qué hace este sistema? (En términos sencillos)

Imagina que gestionas un estacionamiento y necesitas saber:
- ✅ ¿Cuántos espacios de estacionamiento están vacíos ahora mismo?
- ✅ ¿Qué lugares específicos están disponibles?
- ✅ ¿Qué tan lleno está el estacionamiento a lo largo del tiempo?

**¡Este sistema hace exactamente eso, de forma automática!**

Tú proporcionas una imagen o un video de tu estacionamiento y el sistema:
1. Te permite marcar dónde están los espacios de estacionamiento (solo haz clic y arrastra)
2. Utiliza IA para detectar automóviles en esos espacios
3. Te muestra qué espacios están vacíos (verde) y ocupados (rojo)
4. Genera informes detallados con gráficos y estadísticas

**¡No es necesario contar manualmente!** La computadora hace todo el trabajo.

### Ejemplo del Mundo Real

```
Entrada:  Foto de estacionamiento con 50 espacios
Salida: "35 espacios ocupados, 15 disponibles"
        + Mapa visual que muestra qué lugares están libres
        + Informe detallado con gráficos
        + Archivo CSV para análisis de datos
```

---

## 📋 Tabla de Contenidos

- [¿Qué hace este sistema?](#-qué-hace-este-sistema-en-términos-sencillos)
- [Para Estudiantes & Uso Académico](#-para-estudiantes--uso-académico)
- [Descripción General](#-descripción-general)
- [Características](#-características)
- [Inicio Rápido](#-inicio-rápido)
- [Tutorial Paso a Paso](#-tutorial-paso-a-paso)
- [Configuración Detallada](#-configuración-detallada)
- [Uso](#-uso)
- [Configuración](#%EF%B8%8F-configuración)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Cómo Funciona](#-cómo-funciona)
- [Solución de Problemas](#-solución-de-problemas)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)
- [Agradecimientos](#-agradecimientos)

---

## 🎓 Para Estudiantes & Uso Académico

### Por qué este proyecto es perfecto para aprender

Este proyecto es **excelente para fines académicos** porque demuestra:

**Conceptos de Visión Artificial:**
- Procesamiento de imágenes (escala de grises, desenfoque, umbralización)
- Detección de objetos mediante aprendizaje profundo (YOLOv8)
- Procesamiento de video en tiempo real
- Transformaciones de espacio de color (RGB a HSV)
- Operaciones morfológicas

**Habilidades de Ingeniería de Software:**
- Arquitectura de código limpio
- Gestión de configuración
- Manejo de errores y registro (logging)
- Operaciones de entrada/salida de archivos
- Desarrollo de aplicaciones de línea de comandos (CLI)

**Ciencia de Datos y Analítica:**
- Recolección y almacenamiento de datos (CSV)
- Análisis estadístico
- Visualización de datos (gráficos)
- Generación de informes

### Proyectos Académicos que puedes construir

✅ **Proyecto de Fin de Grado** - Sistema completo de estacionamiento inteligente
✅ **Tarea de Visión Artificial** - Implementación de detección de objetos
✅ **Proyecto de Machine Learning** - Aplicación del modelo YOLO
✅ **Proyecto de IoT** - Combinar con sensores para monitoreo en tiempo real
✅ **Proyecto de Análisis de Datos** - Analizar patrones de estacionamiento a lo largo del tiempo
✅ **Artículo de Investigación** - Estudiar patrones de ocupación de estacionamientos

### Resultados de Aprendizaje

Después de estudiar este proyecto, comprenderás:
1. Cómo usar OpenCV para el procesamiento de imágenes
2. Cómo aplicar YOLOv8 para la detección de objetos
3. Cómo construir aplicaciones GUI interactivas
4. Cómo generar informes profesionales
5. Cómo estructurar un proyecto de Python del mundo real
6. Cómo documentar código profesionalmente

### Ruta de Estudio Recomendada

```
Semana 1: Comprender los conceptos básicos (procesamiento de imágenes, OpenCV)
Semana 2: Estudiar YOLO y detección de objetos
Semana 3: Ejecutar el proyecto y experimentar con los parámetros
Semana 4: Modificar y añadir tus propias características
Semana 5: Crear una presentación/informe sobre tus aprendizajes
```

### Citas y Uso Académico

Si utilizas este proyecto en un trabajo académico, por favor cítalo como:

```
Bharath K. (2024). Advanced Car Parking Space Detection System.
GitHub repository. https://github.com/8harath/Car-Parking-Detection
```

**Nota:** Este proyecto fue creado para el proceso de selección del PNT Lab en IIT Tirupati Navishkar por Bharath K de Jain Deemed to be University.

---

## 🎯 Descripción General

Este proyecto proporciona un sistema de detección de espacios de estacionamiento **listo para producción** que combina técnicas clásicas de visión artificial con aprendizaje profundo de vanguardia (YOLOv8) para analizar estacionamientos en tiempo real.

**Ideal para:**
- Proyectos académicos e investigación
- Aplicaciones de ciudades inteligentes (Smart Cities)
- Sistemas de gestión de estacionamientos
- Guía de estacionamiento en tiempo real
- Analítica y reportes de estacionamiento
- Aprender visión artificial y ML

### Capacidades Clave

✅ **Detección en Tiempo Real** - Procesa flujos de video en vivo o imágenes estáticas
✅ **Impulsado por ML** - YOLOv8 para una detección precisa de vehículos
✅ **Configuración Interactiva** - Selección de espacios de estacionamiento mediante arrastrar y soltar
✅ **Informes Completos** - Salidas visuales, de texto y CSV
✅ **Detección de Estacionamiento Especial** - Identifica espacios para personas con discapacidad
✅ **Seguimiento Histórico** - Registro de datos en CSV para analítica
✅ **Listo para Producción** - Manejo de errores y registro robustos

---

## 🌟 Características

### 1. **Selección Interactiva de Espacios de Estacionamiento**
- 🖱️ Arrastra y selecciona múltiples espacios de estacionamiento a la vez
- 📐 Asignación automática de espacios basada en rejilla
- 👁️ Retroalimentación visual durante la selección
- ↩️ Funcionalidad de Deshacer/Rehacer
- 🗑️ Clic derecho para eliminar espacios individuales
- 🔍 Capacidades de zoom y desplazamiento (pan)

### 2. **Detección Inteligente de Vehículos**
- 🤖 Modelo de aprendizaje profundo basado en YOLOv8
- 🚙 Detecta: Automóviles, Motocicletas, Autobuses, Camiones
- 📊 Puntuaciones de confianza para cada detección
- 🎯 Capacidades de detección en tiempo real
- 👀 Maneja oclusiones y visibilidad parcial
- ⚡ Soporte para aceleración por GPU

### 3. **Informes Exhaustivos**
- 📈 **Informes Visuales**: Panel de analítica multipanel
- 📝 **Informes de Texto**: Estadísticas y métricas detalladas
- 💾 **Exportación CSV**: Datos históricos para análisis
- 🎨 **Pantalla Codificada por Colores**: Verde (vacío) / Rojo (ocupado)
- ⏱️ Visualización de estadísticas en tiempo real
- 📊 Seguimiento de la tasa de ocupación

### 4. **Características Avanzadas**
- ♿ Detección de espacios de estacionamiento especiales (marcas amarillas)
- 🔄 Reproducción de video en bucle
- 📍 Seguimiento preciso de coordenadas
- 🛡️ Manejo de errores robusto
- 📝 Registro (logging) detallado
- ⚙️ Configuración centralizada

---

## 🎬 Demo

### Ejemplos de Salida Visual

El sistema genera informes completos con:

1. **Visualización del Estacionamiento** - Espacios codificados por colores con estado de ocupación
2. **Panel de Estadísticas** - Gráficos de barras que muestran el total, ocupados y disponibles
3. **Distribución de Tipos de Espacio** - Gráficos circulares para estacionamiento regular vs. especial
4. **Análisis de Ocupación** - Desglose detallado por tipo de estacionamiento

*Los informes se guardan en el directorio `reports/` con una marca de tiempo*

---

## 🚀 Inicio Rápido

¡Empieza a funcionar en menos de 5 minutos!

### Requisitos Previos

- Python 3.8 o superior
- Gestor de paquetes pip
- (Opcional) GPU compatible con CUDA para un procesamiento más rápido

### Instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/8harath/Car-Parking-Detection.git
cd Car-Parking-Detection

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Ejecutar la aplicación
python run.py --image carParkImg.jpg
```

### Primera Ejecución

1. **Seleccionar Espacios de Estacionamiento**: Haz clic y arrastra para marcar las áreas de estacionamiento
2. **Guardar Diseño**: Presiona `S` para guardar tu configuración de espacios
3. **Detectar Vehículos**: Presiona `D` para ejecutar la detección y generar informes
4. **Ver Resultados**: Revisa el directorio `reports/` para ver las salidas

**Atajos de Teclado:**
- `D` - Detectar vehículos y generar informes
- `S` - Guardar diseño de estacionamiento
- `R` - Reiniciar todas las selecciones
- `Z` - Deshacer última selección
- `Q` - Salir de la aplicación

---

## 📖 Tutorial Paso a Paso

### Guía Completa para Principiantes

Este tutorial asume que nunca has usado el sistema. Sigue estos pasos exactamente:

#### Paso 1: Instalación (5 minutos)

```bash
# Abre tu terminal/símbolo del sistema

# Navega a donde quieras guardar el proyecto
cd Desktop  # o cualquier carpeta de tu preferencia

# Descarga el proyecto
git clone https://github.com/8harath/Car-Parking-Detection.git

# Entra en la carpeta del proyecto
cd Car-Parking-Detection

# Instala las librerías requeridas
pip install -r requirements.txt
```

**¿Qué acaba de pasar?** Descargaste el código e instalaste todas las librerías de Python que necesita.

#### Paso 2: Ejecutar la Aplicación (1 minuto)

```bash
# Inicia el programa
python run.py --image carParkImg.jpg
```

**Lo que verás:** Se abrirá una ventana que muestra una imagen de un estacionamiento.

#### Paso 3: Marcar Espacios de Estacionamiento (3 minutos)

¡Este es el paso más importante! Necesitas decirle a la computadora dónde están los espacios de estacionamiento.

**Cómo marcar espacios:**

1. **Haz clic y mantén presionado** el botón izquierdo del mouse en la esquina **superior izquierda** de un espacio de estacionamiento
2. **Arrastra** hasta la esquina **inferior derecha** de ese espacio
3. **Suelta** el botón del mouse
4. Verás que aparece una rejilla de rectángulos púrpuras: ¡estos son tus espacios marcados!

**Consejos:**
- Puedes marcar múltiples espacios a la vez arrastrando sobre ellos
- Si cometes un error, haz **clic derecho** sobre un espacio para eliminarlo
- Presiona `Z` para deshacer tu última selección
- Presiona `R` para empezar de nuevo completamente

**Práctica:** Intenta marcar de 5 a 10 espacios para familiarizarte.

#### Paso 4: Guardar Tu Diseño (10 segundos)

```
Presiona 'S' en tu teclado
```

**¿Qué pasó?** La computadora guardó las posiciones de los espacios. ¡No tendrás que marcarlos de nuevo!

#### Paso 5: Detectar Vehículos (30 segundos)

```
Presiona 'D' en tu teclado
```

**Qué sucede:**
1. La pantalla mostrará: "🚗 Detecting vehicles..."
2. La IA analizará cada espacio de estacionamiento
3. Espacios verdes = Vacíos
4. Espacios rojos = Ocupados
5. Los informes se generan automáticamente

#### Paso 6: Ver Tus Resultados (2 minutos)

El programa crea varios archivos para ti:

**1. Informe Visual** (`reports/parking_report_YYYYMMDD_HHMMSS.png`)
   - Abre esta imagen para ver gráficos y estadísticas
   - Muestra un panel colorido con gráficas

**2. Informe de Texto** (`reports/parking_report_YYYYMMDD_HHMMSS.txt`)
   - Abre con cualquier editor de texto
   - Contiene números y porcentajes detallados

**3. Datos CSV** (`data/parking_status.csv`)
   - Abre con Excel o Google Sheets
   - Ideal para realizar un seguimiento a lo largo del tiempo

#### Paso 7: Entendiendo el Resultado

Cuando mires el informe visual, verás:

```
┌─────────────────────────────────────────┐
│  Imagen del Estacionamiento (con colores) │
│  Verde = Vacío  |  Rojo = Ocupado       │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Gráfico de Barras: Estadísticas        │
│  Muestra total, ocupados y disponibles   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  Gráficos Circulares: Distribución      │
│  Estacionamiento regular vs. especial  │
└─────────────────────────────────────────┘
```

El informe de texto te indica:
- Número total de espacios de estacionamiento
- Cuántos están ocupados
- Cuántos están disponibles
- Porcentaje de ocupación
- Marca de tiempo de la detección

### Preguntas Comunes de Primera Vez

**P: "¿Tengo que marcar los espacios cada vez que lo ejecuto?"**
R: ¡No! Una vez que presiones `S` para guardar, los espacios se recuerdan. La próxima vez solo presiona `D` para detectar.

**P: "¿Puedo usar mi propia imagen de estacionamiento?"**
R: ¡Sí! Solo usa: `python run.py --image ruta/a/tu/imagen.jpg`

**P: "¿Qué pasa si marco el lugar equivocado?"**
R: Haz clic derecho sobre él para eliminarlo, presiona `Z` para deshacer o presiona `R` para reiniciar todo.

**P: "¿Qué tan precisa es la detección?"**
R: La IA (YOLOv8) tiene una precisión de aproximadamente 90-95%. Puedes ajustar la sensibilidad en `config.py`.

**P: "¿Esto puede funcionar con un video?"**
R: ¡Sí! Usa: `python run.py --video tu_video.mp4`

**P: "¿Dónde se guardan mis informes?"**
R: En la carpeta `reports/` dentro del directorio del proyecto.

### Siguientes Pasos Después del Tutorial

Una vez que te sientas cómodo con lo básico, intenta:

1. **Usar tus propias imágenes** - Toma una foto de cualquier estacionamiento
2. **Ajustar umbrales** - Edita `config.py` para ajustar la detección
3. **Probar el modo video** - Procesa un video de un estacionamiento a lo largo del tiempo
4. **Analizar patrones** - Abre el CSV en Excel para ver tendencias
5. **Modificar el código** - ¡Añade tus propias características!

### Tutorial en Video

*Próximamente: Recorrido en video de YouTube*

---

## 🛠️ Configuración Detallada

### 1. Requisitos del Sistema

**Mínimos:**
- Python 3.8+
- 4GB RAM
- 2GB de espacio libre en disco

**Recomendados:**
- Python 3.10+
- 8GB RAM
- GPU NVIDIA con soporte CUDA
- 5GB de espacio libre en disco

### 2. Pasos de Instalación

#### Opción A: Usando pip (Recomendado)

```bash
# Crear entorno virtual (recomendado)
python -m venv venv

# Activar entorno virtual
# En Windows:
venv\Scripts\activate
# En Unix o MacOS:
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt
```

#### Opción B: Usando conda

```bash
# Crear entorno conda
conda create -n parking-detection python=3.10
conda activate parking-detection

# Instalar dependencias
pip install -r requirements.txt
```

### 3. Verificar Instalación

```bash
# Probar importaciones
python -c "import cv2, numpy, pandas, ultralytics; print('✓ Todas las dependencias instaladas')"

# Verificar disponibilidad de GPU (opcional)
python -c "import torch; print('CUDA disponible:', torch.cuda.is_available())"
```

---

## 💻 Uso

### Uso Básico

#### Procesar una Imagen

```bash
python run.py --image carParkImg.jpg
```

#### Procesar un Video

```bash
python run.py --video carPark.mp4
```

### Uso Avanzado

#### Con Configuración Personalizada

```python
from enhanced_parking_detector import EnhancedParkingDetector

# Inicializar detector
detector = EnhancedParkingDetector(
    image_path='ruta/a/imagen.png',
    video_path='ruta/a/video.mp4'
)

# Procesar imagen
detector.process_image()

# O procesar video
detector.process_video()
```

#### Umbrales Personalizados

Edita `config.py`:

```python
# Ajustar sensibilidad de detección
OCCUPANCY_THRESHOLD = 900  # Menor = más sensible
CONFIDENCE_THRESHOLD = 0.5  # Confianza de YOLOv8 (0-1)

# Ajustar dimensiones del espacio de estacionamiento
PARKING_WIDTH = 107
PARKING_HEIGHT = 48
```

---

## ⚙️ Configuración

Toda la configuración está centralizada en `config.py`:

### Ajustes Clave

| Parámetro | Predeterminado | Descripción |
|-----------|---------|-------------|
| `PARKING_WIDTH` | 107 | Ancho del espacio de estacionamiento en píxeles |
| `PARKING_HEIGHT` | 48 | Alto del espacio de estacionamiento en píxeles |
| `OCCUPANCY_THRESHOLD` | 900 | Umbral de conteo de píxeles para ocupación |
| `CONFIDENCE_THRESHOLD` | 0.5 | Confianza de detección de YOLOv8 |
| `MODEL_PATH` | 'yolov8n.pt' | Ruta al modelo YOLO |
| `CSV_APPEND_MODE` | True | Anexar al CSV vs. Sobrescribir |

### Estructura de Directorios

El sistema crea automáticamente:

```
reports/       # Informes generados
data/          # Archivos de datos CSV
models/        # Modelos de ML
```

---

## 📁 Estructura del Proyecto

```
Car-Parking-Detection/
├── config.py                      # Configuración centralizada
├── enhanced_parking_detector.py   # Lógica principal de detección
├── car_detector.py                # Detección de vehículos basada en YOLO
├── main.py                        # Punto de entrada para procesamiento de video
├── run.py                         # Punto de entrada CLI
├── setup_directories.py           # Inicialización de directorios
├── requirements.txt               # Dependencias de Python
├── README.md                      # Este archivo
├── TROUBLESHOOTING.md            # Problemas comunes y soluciones
├── LICENSE                        # Licencia MIT
├── .gitignore                    # Reglas de ignore de Git
├── carParkImg.jpg                # Imagen de muestra de estacionamiento
├── carPark.mp4                   # Video de muestra de estacionamiento
├── CarParkPos                    # Posiciones de estacionamiento guardadas
├── reports/                      # Informes generados
│   ├── parking_report_YYYYMMDD_HHMMSS.png
│   └── parking_report_YYYYMMDD_HHMMSS.txt
└── data/                         # Archivos de datos CSV
    └── parking_status.csv
```

---

## 🔍 Cómo Funciona

### Descripción General de la Arquitectura

```
┌─────────────────┐
│   Entrada       │
│ (Imagen/Video) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Selección Espacio│
│    (UI Manual)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Proc. Imágenes │
│  (Pipeline CV)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Detección Vehíc.│
│    (YOLOv8)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Análs. Ocupación│
│     de Espacio  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Gen. de Informe │
│  (Visual/CSV)   │
└─────────────────┘
```

### Pipeline de Detección

1. **Pre-procesamiento**
   - Conversión a escala de grises
   - Desenfoque Gaussiano (reducción de ruido)
   - Umbralización adaptativa
   - Desenfoque Mediano
   - Operaciones morfológicas (dilatación)

2. **Detección de Vehículos**
   - Inferencia de YOLOv8 en la imagen completa
   - Filtrado por clases de vehículos (auto, camión, autobús, motocicleta)
   - Aplicación de umbral de confianza
   - Coincidencia de detecciones con los espacios de estacionamiento

3. **Análisis de Ocupación**
   - Extracción de la región de cada espacio de estacionamiento
   - Conteo de píxeles no nulos
   - Comparación contra el umbral
   - Marcado como ocupado/vacío

4. **Detección de Estacionamiento Especial**
   - Conversión al espacio de color HSV
   - Detección de marcas amarillas
   - Identificación de líneas horizontales/verticales
   - Marcado como espacio de estacionamiento especial

---

## 🐛 Solución de Problemas

### Problemas Comunes

#### "ModuleNotFoundError: No module named 'cv2'"

```bash
pip install opencv-python
```

#### "YOLOv8 model not found"

El modelo se descargará automáticamente en la primera ejecución. Asegúrate de tener conexión a internet.

#### "CUDA out of memory"

```python
# En config.py, usa CPU en lugar de GPU
# O reduce la resolución de la imagen
```

#### "No parking spaces detected"

Presiona `R` para reiniciar y redibujar los espacios de estacionamiento. Asegúrate de presionar `S` para guardar.

Para más problemas, consulta [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Así es como puedes ayudar:

1. 🐛 **Reportar Errores**: Abre un "issue" con los detalles
2. 💡 **Sugerir Características**: Comparte tus ideas
3. 🔧 **Enviar PRs**: Haz un fork, crea una rama y envía el PR
4. 📖 **Mejorar Documentación**: Ayúdanos a mejorar la documentación
5. ⭐ **Dar una Estrella**: ¡Demuestra tu apoyo!

### Configuración de Desarrollo

```bash
# Haz fork y clona tu fork
git clone https://github.com/TU_USUARIO/Car-Parking-Detection.git

# Crear rama de característica
git checkout -b feature/caracteristica-increible

# Hacer cambios y commit
git commit -m "Añadir característica increíble"

# Push y crear PR
git push origin feature/caracteristica-increible
```

---

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT; consulta el archivo [LICENSE](LICENSE) para más detalles.

---

## 🙏 Agradecimientos

### Atribución del Proyecto
Este proyecto fue implementado por **Bharath K** de **Jain Deemed to be University** como parte de su entrega de proyecto para el proceso de selección del PNT Lab realizado por IIT Tirupati Navishkar.

### Créditos
- **Inspiración Original**: [Murtaza's Computer Vision Zone](https://www.computervision.zone/)
- **Modelo YOLOv8**: [Ultralytics](https://github.com/ultralytics/ultralytics)
- **Librerías**: OpenCV, PyTorch, Matplotlib, Pandas, NumPy

### Agradecimientos Especiales
- 🏛️ **IIT Tirupati Navishkar** - Por la oportunidad del proceso de selección
- 🎓 **Jain Deemed to be University** - Por el apoyo académico
- 👥 **Comunidad de Código Abierto** - Por las increíbles herramientas y librerías

---

## 📞 Contacto

**Bharath K**
📧 Email: 8harath.k@gmail.com
🌐 Sitio Web: [8harath.me](https://8harath.me)
💻 GitHub: [@8harath](https://github.com/8harath)

---

## 🌟 Historial de Estrellas

Si encuentras este proyecto útil, ¡por favor considera darle una ⭐!

---

## 📊 Estado del Proyecto

- ✅ Características principales: Completas
- ✅ Documentación: Exhaustiva
- ✅ Pruebas: En curso
- 🔄 Mejora continua

---

<div align="center">

**[⬆ Volver Arriba](#-sistema-avanzado-de-detección-de-espacios-de-estacionamiento)**

Hecho con ❤️ por Bharath K

</div>
