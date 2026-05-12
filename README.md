# 🏦 Análisis de Riesgo Crediticio — Modelo Predictivo de Mora

## 📌 Descripción
Proyecto de Machine Learning aplicado al sector financiero. 
Análisis de 150.000 clientes bancarios para predecir qué 
clientes tienen mayor probabilidad de caer en mora, usando 
Python y Random Forest. Dashboard ejecutivo de 4 páginas 
en Power BI con impacto financiero cuantificado.

## 🎯 Problema de negocio
Un banco necesita decidir a quién aprobarle un crédito. 
Sin un modelo predictivo, el banco aprueba a todos y pierde 
dinero con los clientes que no pagan. Este proyecto construye 
un modelo que identifica el 74% de los clientes morosos 
antes de aprobar el crédito — ahorrándole al banco 
$9.7 millones USD.

## 📊 Hallazgos principales
- **74.26% de los clientes morosos detectados** antes de 
  aprobar el crédito
- **$9.711.000 USD de ahorro estimado** — reducción del 
  74.3% en pérdidas
- **RevolvingUtilization es el factor más predictivo** — 
  24.4% de importancia. Clientes que usan más del 70% 
  de su límite de tarjeta tienen alto riesgo
- **El cliente moroso típico:** menor de 46 años, ingreso 
  mensual de $5.840, DebtRatio mayor a 0.48
- **La edad reduce el riesgo** — clientes mayores de 52 
  años son significativamente más cumplidos
- **Random Forest supera a Regresión Logística** en 
  detección de morosos — 1.079 vs 1.065 detectados

## 🔄 Pipeline del proyecto

1. **Limpieza de datos** — tratamiento de 29.731 nulos 
   con imputación por mediana
2. **Detección de outliers** — eliminación de registros 
   con valores imposibles (edad 0, deuda 329.664x ingresos)
3. **Balanceo del dataset** — undersampling para corregir 
   desbalance 93/7 entre clases
4. **Análisis exploratorio** — perfil comparativo moroso 
   vs cumplido con 6 variables
5. **Modelado** — Regresión Logística como baseline y 
   Random Forest como modelo final
6. **Evaluación** — accuracy, precision, recall, F1-score 
   y matriz de confusión
7. **Impacto financiero** — cuantificación del ahorro 
   usando el modelo vs no usarlo

## 🛠️ Herramientas utilizadas
- **Python** — análisis y modelado
- **Pandas** — limpieza y transformación
- **Scikit-learn** — modelos de Machine Learning
- **Matplotlib / Seaborn** — visualizaciones
- **Jupyter Notebook** — documentación del análisis
- **Power BI** — dashboard ejecutivo
- **GitHub** — control de versiones

## 📋 Recomendaciones para el banco
1. Implementar el modelo como filtro previo a la aprobación 
   de créditos — reduce las pérdidas en un 74.3%
2. Priorizar revisión de clientes con RevolvingUtilization 
   mayor al 70% — factor más predictivo con 24.4% 
   de importancia
3. Clientes menores de 46 años con DebtRatio mayor a 0.48 
   requieren análisis adicional antes de aprobar

## ⚠️ Limitaciones
- El dataset es de origen estadounidense — los patrones 
  pueden variar en el mercado colombiano o latinoamericano
- El modelo fue entrenado con datos balanceados artificialmente 
  — en producción el desbalance real debe considerarse
- Los supuestos financieros ($15.000 de préstamo promedio, 
  60% de pérdida por mora) son estimaciones — el impacto 
  real depende del portafolio específico del banco

## 📁 Fuente de datos
Give Me Some Credit — Kaggle  
[kaggle.com/c/GiveMeSomeCredit](https://www.kaggle.com/c/GiveMeSomeCredit)

## 📷 Capturas del dashboard
### Resumen Ejecutivo
![Resumen](imagenes/pagina1_resumen.png)

### Perfil del Cliente Moroso
![Perfil](imagenes/pagina2_perfil.png)

### Resultados del Modelo
![Modelo](imagenes/pagina3_modelo.png)

### Impacto Financiero
![Financiero](imagenes/pagina4_financiero.png)

## 👤 Autor
Camilo Román Beodya  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/camilo-rom%C3%A1n-6b9828404/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/camiloroman-dataanalyst)