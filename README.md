# Predicción del volumen exportado de fruta fresca chilena con variables climáticas

Trabajo Integrado Grupal (TIG) · Ciencia de Datos · Universidad Andrés Bello · Primavera 2026
Profesor: Felipe Cárcamo Jiménez · Autora: María Olivia Leyton Fuenzalida

## Pregunta

¿Las heladas, la lluvia, el calor extremo y el déficit hídrico en las zonas productoras mejoran la predicción del volumen mensual exportado de fruta fresca chilena, comparado con un modelo que usa solo la historia del volumen?

Se trabaja con 8 especies (cereza, uva, manzana, arándano, palta, kiwi, ciruela y nectarín), datos mensuales de 2014 a 2025, entrenamiento de 2015 a 2022 y prueba fuera de muestra de 2023 a 2025.

## Resultados principales (período de prueba 2023–2025)

| Modelo | MAE (t) | RMSE (t) | WAPE (%) |
| --- | --- | --- | --- |
| Random Forest con clima | 6.763 | 14.444 | 23,65 |
| Ridge con clima | 6.804 | 14.590 | 23,79 |
| Random Forest sin clima | 7.237 | 15.032 | 25,31 |
| Ingenuo estacional | 7.257 | 16.620 | 25,38 |
| Ridge sin clima | 7.333 | 16.281 | 25,64 |
| XGBoost sin clima | 8.260 | 17.874 | 28,89 |
| XGBoost con clima | 11.284 | 76.173 | 39,46 |

- El mejor modelo (Random Forest con clima) reduce el WAPE de 25,38% a 23,65% frente al ingenuo estacional.
- La mejora se concentra en palta, nectarín, cereza y ciruela; en kiwi, manzana, arándano y uva el clima no ayuda.
- Los resultados muestran capacidad predictiva, no causalidad.

El detalle está en el informe técnico: reports/informe_TIG.pdf.

## Estructura del repositorio

```
tig-fruta-clima/
├── TIG_fruta_clima.ipynb        Notebook completo (EDA, preparación, modelos, evaluación)
├── requirements.txt             Dependencias de Python
├── LICENSE                      Licencia del código (MIT)
├── data/
│   ├── raw/
│   │   ├── aduana/              13 archivos de Aduanas: exportación por producto, peso (kg)
│   │   ├── BDatos_Infraestructura fruticola.xlsx   Kilos embalados por especie y región (CIREN-ODEPA)
│   │   └── clima_regiones.csv   Clima diario por región, ya agregado desde CR2MET
│   └── processed/
│       ├── base_especie_mes.csv Base final especie × mes con variables del modelo
│       ├── metricas_prueba.csv  Métricas de los 7 modelos en 2023–2025
│       ├── aporte_clima.csv     Mejora del WAPE al agregar clima, por especie y modelo
│       └── hiperparametros.csv  Hiperparámetros elegidos por validación cruzada
└── reports/
    └── figures/                 Figuras del análisis exploratorio y de la evaluación
```

## Fuentes de datos

| Fuente | Institución | Enlace | Período | Uso |
| --- | --- | --- | --- | --- |
| Exportación por productos, peso (kg), mensual | Servicio Nacional de Aduanas | [aduana.cl](https://www.aduana.cl/exportacion-por-productos/aduana/2020-04-02/091449.html) | 2014–2025 | Variable objetivo |
| CR2MET v2.5_best: precipitación y temperaturas mínima y máxima diarias (grilla 0,05°) | Centro de Ciencia del Clima y la Resiliencia (CR2) | [ftp.cr2.cl](https://ftp.cr2.cl/browse/cr2met/v2.5_best/) · [DOI 10.5281/zenodo.7529682](https://zenodo.org/records/7529682) | 2012–2025 | Indicadores climáticos |
| Base de datos de infraestructura frutícola | CIREN y ODEPA (Catastro Frutícola) | [Biblioteca Digital ODEPA](https://bibliotecadigital.odepa.gob.cl/bitstreams/7663b593-c885-4b86-9b36-777fe2072b78/download) | Catastros 2013–2025 | Pesos regionales por especie |

Los archivos de Aduanas y de CIREN-ODEPA son datos públicos y se incluyen tal como se descargaron. Los archivos diarios de CR2MET (varios GB) **no** se incluyen: el repositorio trae `clima_regiones.csv`, que es el resumen por región que genera el notebook. Para regenerarlo desde cero, ver la opción C más abajo.

## Cómo ejecutar

El notebook está pensado para Google Colab. Tiene tres interruptores en la celda de configuración:

| Interruptor | Qué hace |
| --- | --- |
| `MODO_DEMO` | `True` usa datos inventados solo para probar el flujo. Debe quedar en `False`. |
| `USAR_DRIVE` | `True` lee y guarda en `MyDrive/tig-fruta-clima`; `False` usa la carpeta actual. |
| `DESCARGAR_CR2MET` | `True` descarga y agrega CR2MET; `False` usa `data/raw/clima_regiones.csv`. |

### Opción A: desde este repositorio (recomendada, unos 5 minutos)

1. Abrir un notebook nuevo en [Google Colab](https://colab.research.google.com/) y ejecutar:
   ```
   !git clone https://github.com/[usuario]/tig-fruta-clima.git
   %cd tig-fruta-clima
   ```
2. Abrir `TIG_fruta_clima.ipynb` desde Colab (Archivo → Abrir notebook → GitHub) o subirlo.
3. En la celda de configuración dejar `MODO_DEMO = False`, `USAR_DRIVE = False` y `DESCARGAR_CR2MET = False`.
4. Ejecutar todo (Entorno de ejecución → Ejecutar todas). Los resultados quedan en `data/processed/` y las figuras en `reports/figures/`.

### Opción B: con Google Drive

1. Copiar la carpeta del repositorio a `MyDrive/tig-fruta-clima`.
2. Abrir el notebook en Colab con `MODO_DEMO = False`, `USAR_DRIVE = True` y `DESCARGAR_CR2MET = False`.
3. Ejecutar todo y autorizar el acceso a Drive cuando lo pida.

### Opción C: regenerar el clima desde CR2MET

Con `DESCARGAR_CR2MET = True` el notebook descarga los archivos mensuales de 2012 a 2025, calcula el resumen por región y lo guarda en `data/raw/clima_regiones.csv`. Tarda varias horas. Si se interrumpe, se puede volver a ejecutar: guarda cada año en `data/raw/cr2met_por_anio/` y retoma desde el último terminado.

### Ejecución local (opcional)

```
pip install -r requirements.txt
jupyter notebook TIG_fruta_clima.ipynb
```

Con `USAR_DRIVE = False` y `DESCARGAR_CR2MET = False`.

## Reproducibilidad

- Semilla fija (`SEMILLA = 42`) para Random Forest y XGBoost.
- Corte temporal estricto: entrenamiento hasta diciembre de 2022 y prueba de enero de 2023 a diciembre de 2025.
- Período de referencia de la anomalía de lluvia, imputación y escalado calculados solo con entrenamiento.
- Hiperparámetros elegidos con validación cruzada temporal de 5 particiones dentro del entrenamiento.

## Uso de inteligencia artificial

Se usó Claude (Anthropic) como apoyo para estructurar el proyecto, escribir y depurar código y redactar borradores. Las decisiones, la ejecución con datos reales y la revisión de resultados son de la autora. El detalle está en la sección "Uso de inteligencia artificial" del informe y del notebook.

## Licencia

El código se publica bajo licencia MIT (ver `LICENSE`). Los datos pertenecen a sus instituciones de origen: Servicio Nacional de Aduanas, CR2 (ver las condiciones de uso de CR2MET en su página de Zenodo) y CIREN-ODEPA. Al usarlos, cite la fuente original.
