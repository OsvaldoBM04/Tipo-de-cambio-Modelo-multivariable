# Modelo multivariable del tipo de cambio en México

Este repositorio presenta un ejercicio de análisis econométrico aplicado para estudiar la relación entre el tipo de cambio FIX y variables macroeconómicas clave en México, utilizando información mensual proveniente del Banco de México.

El proyecto está orientado a mostrar una metodología clara, reproducible y basada en buenas prácticas para el análisis de series de tiempo macroeconómicas en Python.

---

## 📌 Objetivo

Analizar la relación contemporánea entre el tipo de cambio y un conjunto de fundamentos macroeconómicos, específicamente:

- Reservas internacionales
- Balanza comercial
- Tasa de interés objetivo

El ejercicio se enfoca en un modelo multivariable estático como primera aproximación empírica, dejando el análisis dinámico (modelos VAR) para un trabajo independiente.

---

## 📊 Datos

Los datos se obtienen directamente de la API oficial del Banco de México (SIE), lo que garantiza:

- Transparencia
- Reproducibilidad
- Actualización automática de la información

Las series se transforman a frecuencia mensual y se someten a procesos de limpieza y validación antes de su análisis.

---

## 🧠 Metodología

El flujo de trabajo incluye:

1. Descarga automatizada de datos vía API
2. Análisis exploratorio gráfico
3. Transformaciones logarítmicas
4. Pruebas de estacionariedad (ADF)
5. Estimación del modelo en primeras diferencias
6. Diagnóstico de multicolinealidad (VIF)

El modelo se estima mediante Mínimos Cuadrados Ordinarios (OLS), interpretando los coeficientes como asociaciones contemporáneas entre variables.

---

## ⚠️ Alcances y limitaciones

- El modelo no captura relaciones dinámicas ni efectos rezagados.
- Los resultados no deben interpretarse como causales.
- El análisis sirve como base para extensiones más avanzadas, como modelos VAR y análisis de impulso-respuesta.

---

## 🛠️ Requisitos técnicos

- Python 3.10 o superior
- Librerías principales:
  - pandas
  - numpy
  - requests
  - statsmodels
  - matplotlib
  - python-dotenv

---

## 🔐 Uso de la API de Banxico

Para ejecutar el notebook es necesario contar con un token de acceso a la API del Banco de México.

## 👤 Autor

Osvaldo  
Economía aplicada | Análisis de datos | Series de tiempo
