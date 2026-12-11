# Balanceo de Datos e Interpretabilidad en Riesgo Crediticio (XAI)

Repositorio de trabajo desarrollado durante el **Servicio Social** en el programa *Apoyo a la Investigación* de la carrera de **Actuaría (Facultad de Ciencias, UNAM)** por **Fabián Alexis Bernabé Cruz**.

> **Versión completa, ejecutada y consolidada en el portafolio principal:**
> - **Notebook completo (German Credit + HMEQ, XGBoost + Random Forest, SHAP + LIME, Shapiro-Wilk / Friedman / Nemenyi):**  
>   [`13_Credit_Risk_Balancing_Interpretability.ipynb`](https://github.com/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/13_Credit_Risk_Balancing_Interpretability.ipynb)
> - **Artículo / Reporte técnico en PDF:**  
>   [`Balancing_and_Interpretability_in_Credit_Risk.pdf`](https://github.com/fabianalexisbernabecruz-code/portafolio-actuaria-unam/blob/main/investigacion/Balancing_and_Interpretability_in_Credit_Risk.pdf)

---

## Resumen del Proyecto

El desbalance de clases (*Class Imbalance*) es estructural en carteras de riesgo crediticio. Este estudio evalúa empíricamente cómo las técnicas de remuestreo aleatorio (**RUS** y **ROS**) alteran no solo el desempeño predictivo (**AUC**, **F1-Score**), sino la **estabilidad de las explicaciones locales** (**SHAP** y **LIME**) medidas mediante el Coeficiente de Variación (**CV**) y el *Sequential Rank Agreement* (**SRA**, $d=1$).

## Contenido de este Repositorio

- `Investigación_Balanceo_e_Interpretabilidad_en_Riesgo_Crediticio.ipynb`: Cuaderno preliminar de experimentación sobre *German Credit Risk*.
- `german_credit_data.csv` / `german_credit.csv`: Conjuntos de datos de riesgo crediticio (*German Credit*).
- `default_of_credit_card_clients.csv`: Conjunto de datos auxiliar de incumplimiento en tarjetas de crédito.

---

*Fabián Alexis Bernabé Cruz — Actuaría, Facultad de Ciencias, UNAM* · [Portafolio Completo](https://github.com/fabianalexisbernabecruz-code/portafolio-actuaria-unam)
