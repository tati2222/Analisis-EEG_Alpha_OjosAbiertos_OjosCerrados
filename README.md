# Análisis de actividad alfa en EEG durante ojos abiertos y ojos cerrados

Proyecto de neurociencia computacional: se analiza y compara la potencia espectral de la banda alfa (8–13 Hz) del EEG en reposo, durante ojos abiertos (OA) y ojos cerrados (OC), en una muestra de 37 mujeres de 60 a 80 años.

 Pregunta de investigación

¿Cómo varía la potencia de la actividad alfa (8–13 Hz) entre las condiciones de ojos abiertos y ojos cerrados en mujeres de entre 60 y 80 años?

# Dataset
Fuente: OpenNeuro ds005420
Título original: Resting state EEG with closed eyes and open eyes in females from 60 to 80 years old.
Muestra: 37 participantes (37 registros de ojos cerrados, 35 de ojos abiertos; 35 participantes cuentan con ambas condiciones).
Formato: EDF, organizado según la convención BIDS.
Frecuencia de muestreo: 500 Hz. Canales: 20 (19 EEG según el sistema 10-20 + 1 canal ocular bipolar LOC-ROC).

Los datos no están incluidos en este repositorio (son ~0.4 GB y ya están alojados públicamente en OpenNeuro). Se descargan automáticamente al correr la primera celda del notebook.


# Cómo correrlo

El notebook está pensado para Google Colab (necesita acceso a internet para descargar el dataset desde OpenNeuro).

# Metodología 
Inventario de participantes y condiciones (OA/OC).
Auditoría de calidad: duración, frecuencia de muestreo, canales, amplitudes, filtros declarados en los metadatos BIDS.
Hallazgo documentado (QC-001): 4 registros (sub-40/OA, sub-45/OA, sub-49/OC, sub-9/OA) declaran un filtro pasa-bajos distinto (30 Hz en vez de 60 Hz) — no afecta la banda alfa de interés.
Exclusión por duración: se excluye todo registro de menos de 60 segundos (criterio justificado por la distribución real de duraciones: el único caso, sub-29/OC, dura ~13 s, un valor atípico frente al resto de la muestra).
Preprocesamiento: filtro 1–40 Hz, anotación de artefactos de amplitud, corrección con ICA (criterio semi-automático: correlación con canal ocular + proporción de energía de alta frecuencia + ica.find_bads_eog).
Estimación de la densidad espectral de potencia (método de Welch, ventanas de 2 s con 50% de solape).
Cálculo de potencia alfa (8–13 Hz) en canales occipitales (O1, O2) y Pz.
Comparación intraindividual OA vs. OC (test de Wilcoxon pareado + corrección por FDR), sobre los participantes con ambas condiciones válidas.
Visualización de resultados.
#Resultados

Pendiente — se agregan en results/ una vez corrido el pipeline completo.

#Alcances y limitaciones

Los resultados describen esta muestra específica (mujeres de 60 a 80 años) y no deben generalizarse automáticamente a otras edades, sexos o poblaciones. La comparación principal es intraindividual, sobre los participantes con ambas condiciones y registros que superan el control de calidad.

#Herramientas

Python, Google Colab, MNE-Python, NumPy, Pandas, SciPy, Matplotlib, Seaborn, statsmodels. Ver requirements.txt para versiones exactas.

#Datos y ética

El dataset es público, fue compartido de forma anonimizada por sus autores originales a través de OpenNeuro, y su uso secundario con fines de análisis no requiere aprobación ética adicional. Se cita la fuente original en la sección de referencias.

#Licencia

Todos los derechos reservados (ver LICENSE). Este repositorio se comparte con fines de evaluación académica y portafolio; no se autoriza su reutilización, modificación o redistribución sin permiso previo del autor. El dataset tiene su propia licencia, definida por OpenNeuro/sus autores.

#Cómo citar

Ver CITATION.cff.

#Referencias
OpenNeuro dataset ds005420: https://openneuro.org/datasets/ds005420
Gramfort, A. et al. (2013). MEG and EEG data analysis with MNE-Python. Frontiers in Neuroscience, 7, 267.
