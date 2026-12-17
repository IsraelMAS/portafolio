<div align="center">

# 👋 Hola, soy Israel Angulo Salas

### Data Engineer · Azure Databricks · Data Factory · PySpark · SQL · Power BI

[![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)](https://databricks.com)
[![Spark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](https://spark.apache.org)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](#)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=for-the-badge&logo=delta&logoColor=white)](https://delta.io)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)](https://aws.amazon.com)
[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)

</div>

---

## 🏗️ Sobre mí

**Data Engineer** con **+3 años de experiencia** en **MATT Ingeniería S.A.C.** (desde febrero de 2023), donde construyo y mantengo los procesos de datos de la empresa en **Microsoft Azure**: ingesta con **Azure Data Factory**, transformación con **Azure Databricks (PySpark + Delta Lake)** en arquitectura **medallion** y modelos de datos para reportes en **Power BI**.

Soy **egresado técnico de Computación e Informática (CIBERTEC)** y tengo base de desarrollo backend (Java, C#, SQL), lo que me ayuda a integrar datos desde aplicaciones y bases transaccionales.

Mi enfoque: pipelines **ordenados, con validaciones de calidad y fáciles de mantener**, que entreguen datos confiables al negocio.

```
📍 Lima, Perú
📧 israel.angulo.salas4@gmail.com
🔗 https://www.linkedin.com/in/israel-angulo-salas-9b7781299/
```

---

## 🎯 Stack Técnico

### Servicios de datos

| Categoría | Tecnologías | Nivel |
|-----------|-------------|-------|
| **Orquestación e ingesta** | Azure Data Factory (pipelines, cargas incrementales, triggers, parametrización, linked services) | ⭐⭐⭐⭐ |
| **Procesamiento** | Azure Databricks (PySpark, Delta Lake, Jobs programados, arquitectura medallion) | ⭐⭐⭐⭐ |
| **Almacenamiento** | ADLS Gen2 (capas bronze / silver / gold), Azure SQL Database | ⭐⭐⭐⭐ |
| **Bases de datos** | SQL Server (T-SQL, procedimientos almacenados), MySQL, Oracle SQL | ⭐⭐⭐⭐⭐ |
| **Modelado y BI** | Modelo relacional y dimensional (esquema estrella), Power BI | ⭐⭐⭐⭐ |
| **AWS** | S3, Glue, Athena | ⭐⭐⭐ |
| **IA generativa** | Azure OpenAI con Python (clasificación y resumen), RAG | ⭐⭐⭐ |

> ⭐⭐⭐⭐⭐ uso diario y autónomo · ⭐⭐⭐⭐ uso frecuente en producción · ⭐⭐⭐ proyectos y prototipos

### Herramientas y buenas prácticas

| Categoría | Herramientas |
|-----------|-------------|
| **Calidad de datos** | Validaciones en pipelines: nulos, duplicados, rangos, reglas de negocio, tablas de cuarentena |
| **Control de versiones** | Git, GitHub |
| **Contenedores** | Docker |
| **Desarrollo backend** | Java (Spring Boot), C# (ASP.NET Core), APIs REST |

### Lenguajes

```text
SQL (T-SQL / Spark SQL)  ████████████████████████████████░░░░  90%
Python / PySpark         ██████████████████████████████░░░░░░  85%
Power BI (DAX básico)    ██████████████████████████░░░░░░░░░░  75%
Java / C#                ███████████████████████░░░░░░░░░░░░░  65%
AWS (Glue / Athena)      █████████████████████░░░░░░░░░░░░░░░  60%
```

---

## 💼 Experiencia

### Data Engineer – Azure Databricks & Data Factory · MATT Ingeniería S.A.C.
*Feb 2023 – Actualidad · Lima, Perú (híbrido)*

- Pipelines de ingesta con **Azure Data Factory** desde **SQL Server y MySQL** hacia **ADLS Gen2**, con cargas incrementales diarias de ~15 tablas.
- Transformación de datos en **Azure Databricks** (Python, **PySpark**, **Delta Lake**) con arquitectura **medallion** (bronze / silver / gold) y Jobs programados.
- Modelos relacionales y dimensionales (**esquema estrella**) en **Azure SQL Database** como base de reportes e indicadores en **Power BI**.
- Optimización de cargas y consultas, **procedimientos almacenados en T-SQL** y validaciones de calidad en los pipelines.
- Integración de datos en **AWS (S3, Glue, Athena)** y prototipos de **IA generativa con Azure OpenAI** y Python para clasificar y resumir incidencias.

---

## 🚀 Proyectos de práctica

> Proyectos personales con **datos de ejemplo**, para mostrar lo que aplico en mi trabajo. No contienen código ni datos de la empresa.

### 📂 [01 — Lakehouse Medallion en Azure](./projects/01-lakehouse-medallion/)
> **Pipeline de punta a punta con ADF + Databricks + Delta Lake**

Ingesta desde una base SQL hacia ADLS Gen2 con Azure Data Factory, transformación por capas bronze / silver / gold con PySpark y Delta Lake, y un modelo estrella listo para Power BI.

**Stack:** `Azure Data Factory` `Azure Databricks` `PySpark` `Delta Lake` `ADLS Gen2` `Power BI`

---

### 📂 [02 — Procesamiento de eventos casi en tiempo real](./projects/02-realtime-analytics/)
> **Ejemplo de streaming con detección simple de anomalías**

Lectura de eventos en streaming, agregaciones por ventana de tiempo y marcado de valores fuera de rango.

**Stack:** `Databricks Structured Streaming` `PySpark` `Delta Lake` `Python`

---

### 📂 [03 — Validaciones de calidad de datos](./projects/03-data-quality-framework/)
> **Reglas reutilizables por capa y tabla de cuarentena**

Funciones de validación (nulos, duplicados, rangos y reglas de negocio) aplicadas en cada capa, con los registros rechazados enviados a una tabla de cuarentena y un resumen de calidad por carga.

**Stack:** `PySpark` `Delta Lake` `pytest` `Power BI`

---

## 🎓 Formación

```
2025 - 2026  │  Computación e Informática — CIBERTEC
              │  Egresado técnico
              │  Certificaciones modulares: Gestión de Base de Datos,
              │  Algoritmos y Lógica Computacional, Back End, Front End
```

---

## 📫 Contacto

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/israel-angulo-salas-9b7781299/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:israel.angulo.salas4@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IsraelMAS/portafolio)

</div>

---

<div align="center">
  <sub>⚡ "Datos bien cargados, bien validados y listos para que el negocio tome decisiones."</sub>
</div>
