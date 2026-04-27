# 🚀 Plataforma de Datos Mineros — Lakehouse End-to-End en Microsoft Fabric

## 🧭 Resumen Ejecutivo

Este proyecto implementa una **plataforma de datos de nivel productivo** para una empresa minera utilizando una arquitectura moderna tipo Lakehouse en Microsoft Fabric, apoyándose en Apache Spark y Delta Lake.

Simula flujos de datos industriales reales, transformando datos operacionales crudos en **datasets confiables y listos para analítica**, siguiendo el patrón de arquitectura Medallion.

---

## 🧩 Problema de Negocio

Las operaciones mineras generan grandes volúmenes de datos desde múltiples fuentes como:

- Equipos (camiones)
- Registros de producción
- Minas

Los principales desafíos son:

- Falta de modelos de datos estandarizados  
- Baja calidad de datos  
- Escasa visibilidad operativa  
- Procesos de reporting ineficientes  

👉 Este proyecto resuelve estos problemas mediante una **plataforma escalable, gobernada y orientada a analítica**.

---

## 🏗️ Arquitectura de la Solución

La solución sigue una arquitectura Lakehouse con capas de refinamiento:

- **Bronze** → Ingesta de datos crudos  
- **Silver** → Datos limpios y validados  
- **Gold** → Datos agregados para negocio  

✔ Implementado en Fabric Lakehouse  
✔ Uso de tablas Delta con transacciones ACID  
✔ Optimizado para analítica y BI  

---

## 📊 Diagrama de Arquitectura

![Arquitectura](architecture/architecture.png)

---

## ⚙️ Tecnologías Utilizadas

| Capa | Tecnología |
|------|--------|
| Almacenamiento | Microsoft Fabric Lakehouse (OneLake) |
| Procesamiento | Apache Spark (PySpark) |
| Formato | Delta Lake / Parquet |
| Orquestación | Notebooks / Pipelines de Fabric |
| Generación de datos | Faker |
| Analítica | SQL Endpoint / Power BI |

---

## 🧱 Modelo de Datos

### Entidades Principales

- Minas  
- Equipos (Camiones)  
- Registros de Producción  

### Tabla de Hechos

- `production_logs`

### Dimensiones

- `mines`  
- `equipment`  

---

## 🔄 Diseño del Pipeline de Datos

### 1. Ingesta de Datos (Bronze)

- Fuente: archivos CSV (datos simulados)  
- Ingesta mediante Apache Spark  
- Almacenamiento en tablas Delta  

Características:

- Schema-on-read  
- Capa inmutable  
- Trazabilidad histórica  

---

### 2. Transformación de Datos (Silver)

- Manejo de valores nulos  
- Conversión de tipos de datos  
- Filtrado de calidad  
- Enriquecimiento básico  

Salida principal:

- `slv_logmineria`

---

### 3. Capa de Consumo (Gold)

Datasets listos para negocio:

- `gold_production_by_mine`  
- `gold_production_by_camiones`  
- `gold_production_by_mineral`  

Optimizados para:

- Consultas BI  
- KPIs  
- Análisis de negocio  

---

## 📈 Métricas Generadas

- Producción total por mina  
- Eficiencia por equipo (toneladas por camión)  
- Distribución por tipo de mineral  

---

## 🧠 Principios de Ingeniería Aplicados

### ✔ Arquitectura de Datos
- Medallion Architecture  
- Separación de capas (raw → refined)

### ✔ Calidad de Datos
- Filtrado de registros inválidos  
- Validación de esquema  

### ✔ Escalabilidad
- Procesamiento distribuido con Spark  
- Almacenamiento columnar  

### ✔ Confiabilidad
- Transacciones ACID con Delta Lake  
- Procesos idempotentes  

---

## 📂 Estructura del Repositorio

```bash
mining-data-platform/
│
├── data_generator/
├── notebooks/
│   ├── bronze_ingesta
│   ├── silver_transformation
│   ├── gold_analytics
│
├── architecture/
│   └── architecture.png
│
└── README.md
```
---