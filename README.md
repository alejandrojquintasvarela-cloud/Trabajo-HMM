# Modelos Ocultos de Markov: Fundamentos, Algoritmos Clásicos y Clasificación de Series Temporales

Exploración de los Modelos Ocultos de Markov (HMM) desde sus fundamentos hasta su aplicación práctica en un problema de clasificación de patrones temporales.

Se implementan desde cero los tres algoritmos clásicos asociados a un HMM — *Forward* (evaluación de verosimilitud), *Viterbi* (decodificación de la secuencia de estados más probable) y *Baum-Welch* (entrenamiento mediante EM) — validándolos frente a la librería `hmmlearn`. Se comparan además distintas variantes de HMM (emisión gaussiana vs. mezcla de gaussianas, topología ergódica vs. left-to-right) y se resuelve un caso de uso real: el diagnóstico de averías en maquinaria industrial a partir de secuencias temporales de sensores, distinguiendo entre fallo de componente, uso indebido y funcionamiento normal.

## Contenido

- `PR6_TSST_portfolio.ipynb` — notebook con todo el desarrollo, organizado en:
  1. Definición y muestreo de un HMM Gaussiano
  2. Comparativa entre variantes de HMM
  3. Problema de evaluación (Forward)
  4. Problema de decodificación (Viterbi)
  5. Problema de entrenamiento (Baum-Welch)
  6. Aplicación: clasificación de averías industriales

## Datos

El caso de uso de la Sección 7 requiere los siguientes ficheros (incluidos en este directorio, en `data/`):
- `sin_averias.csv`
- `fallo_componente.csv`
- `uso_inapropiado.csv`
- `test.csv`

Cada uno contiene secuencias normalizadas de vibración y velocidad de funcionamiento capturadas por sensores. El resto del notebook (secciones 1-5) trabaja únicamente con datos sintéticos generados en el propio notebook, sin dependencias externas.

## Cómo ejecutarlo

```bash
pip install hmmlearn numpy scipy matplotlib pandas
jupyter notebook PR6_TSST_portfolio.ipynb
```

Ejecutar desde este mismo directorio para que las rutas relativas a `data/` funcionen correctamente.

## Tecnologías

Python · hmmlearn · NumPy · SciPy · Pandas · Matplotlib
