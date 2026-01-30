# 📈 InvestmentCompass - Análisis de Tendencias de Inversión

<p align="center">
  <img src="assets/logo2.png" width="100%" alt="InvestmentCompass Logo">
</p>

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

## 📋 Descripción

**InvestmentCompass** es una solución integral desarrollada para el **Banco de Inversión Latinoamericano (BILA)**. Su objetivo es democratizar el acceso a estrategias de inversión personalizadas, permitiendo a los usuarios identificar su perfil de riesgo y visualizar proyecciones financieras basadas en datos históricos reales.

El proyecto combina análisis de datos financieros (ETL), machine learning (Random Forest) y una interfaz interactiva para ofrecer recomendaciones de portafolio optimizadas.

## 🚀 Características Principales

- **Perfilamiento de Riesgo**: Cuestionario interactivo para clasificar al inversor (Conservador, Moderado, Agresivo).
- **Optimización de Portafolio**: Algoritmos que sugieren la mejor distribución de activos (Bonos, ETFs, Acciones, Criptomonedas).
- **Proyecciones Financieras**: Modelos de ML que estiman el rendimiento a 3, 5 y 10 años.
- **Dashboard Interactivo**: Visualización clara de métricas, volatilidad y crecimiento esperado.

## 🛠️ Tecnologías Utilizadas

- **Frontend**: Streamlit
- **Procesamiento de Datos**: Pandas, NumPy, YFinance (Yahoo Finance API)
- **Machine Learning**: Scikit-learn (Random Forest Regressor)
- **Visualización**: Matplotlib, Seaborn

## 💻 Instalación y Uso

1.  **Clonar el repositorio**:
    ```bash
    git clone https://github.com/tu-usuario/C22-36-n-data-bi.git
    cd C22-36-n-data-bi
    ```

2.  **Crear y activar un entorno virtual** (opcional pero recomendado):
    ```bash
    python -m venv venv
    # En Windows:
    .\venv\Scripts\activate
    # En Mac/Linux:
    source venv/bin/activate
    ```

3.  **Instalar dependencias**:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Ejecutar la aplicación**:
    ```bash
    streamlit run app.py
    ```

## 📊 Estructura del Proyecto

```
C22-36-n-data-bi/
├── app.py                  # Aplicación principal de Streamlit
├── data_loader.py          # Módulo de carga y procesamiento de datos (ETL)
├── portfolio_analysis.py   # Lógica de análisis y optimización de portafolios
├── ml_predictor.py         # Modelo de Machine Learning para proyecciones
├── requirements.txt        # Dependencias del proyecto
├── assets/                 # Imágenes y recursos estáticos
└── README.md               # Documentación
```

## 👥 Equipo

| Manuel Carruitero | José Ardiles | Mario Hernández |
| :---: | :---: | :---: |
| <img src="https://avatars.githubusercontent.com/u/12752331?v=4" width="100"><br>[GitHub](https://github.com/mcarruitero) | <img src="https://avatars.githubusercontent.com/u/56092179?v=4" width="100"><br>[GitHub](https://github.com/JoseloArdiles) | <img src="https://avatars.githubusercontent.com/u/152358919?v=4" width="100"><br>[GitHub](https://github.com/mao-bio) |

---
Desarrollado con ❤️ para No Country - Simulación Laboral.
