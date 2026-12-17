# Telco Customer Churn Dashboard

Dashboard interactivo bilingüe (español e inglés) para explorar el abandono de clientes de una empresa de telecomunicaciones.

## Acceso al dashboard

**[Abrir dashboard interactivo](https://alexmadu56.github.io/customer-churn-telco-dashboard/)**

## Funcionalidades

- Indicadores generales de abandono.
- Análisis comparativo por segmentos.
- Exploración de cargos mensuales observados.
- Resultados del modelo predictivo.
- Interpretabilidad mediante SHAP.
- Interfaz en español e inglés.
- Temas claro y oscuro.

## Datos y tecnologías

Se utiliza el dataset [Telco Customer Churn de IBM](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

El dashboard utiliza exclusivamente datos agregados y explicaciones globales. No publica registros individuales ni identificadores de clientes.

Desarrollado con JavaScript, Vite, Apache ECharts, HTML, CSS y Python.

## Proyecto original

Este repositorio contiene el dashboard y los recursos necesarios para su funcionamiento.

El análisis estadístico completo, el tratamiento de datos, el entrenamiento y la evaluación del modelo están disponibles en:

**[Customer Churn Prediction - Repositorio original](https://github.com/AlexMadu56/customer-churn-prediction)**

## Ejecución local

Requiere Node.js 22.12 o posterior.

```bash
npm ci
npm run dev
```

Para generar la versión de producción:

```bash
npm run build
```