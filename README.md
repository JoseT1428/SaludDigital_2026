# 🏦 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub
## 📘 Descripción General

El proyecto simula un caso real del sector Salud, desde la creación y depuración de datos, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   └── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   └── pacientes_atendidos_por_servicio.png
│   └── distribución_por_sexo.png
│   └── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   └── job_jenkins1.png
│   └── job_jenkins2.png
│   └── job_jenkins3.png
│   └── job_jenkins4.png
│   └── job_jenkins5.png
│
├── git/
│   └── 1er_commit.png
│   └── 2do_commit.png
│   └── 3er_commit.png
│   └── 4to_commit.png
│   └── 5to_commit_atlas.png
│   └── 5to_commit_compass.png
│   └── 6to_commit.png
│   └── 7to_commit.png
│
├── scripts/
│   └── 1_Crear_Carpetas.ipynb
│   └── 2_Crear_Estructura.ipynb
│   └── 3_Generar_Data_Turismo.ipynb
│   └── 4_Proceso_ETL.ipynb
│   └── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
├── .env
├── .env.example
├── .gitignore
├── main.ipynb
```
## 👨‍🏫 Autor

```bash
Proyecto desarrollado aplicando conceptos de Big Data, Vs Code, Python, MongoDB y Jenkins.
José Agustín Trujillo Bazán
Fecha: 14.12.2026
```

## 📊 Resultados Visuales y Conclusiones

### Gráficos Generados (`reports/`)
* **Pacientes Atendidos por Servicio:** `reports/pacientes_atendidos_por_servicio.png`
* **Distribución por Sexo:** `reports/distribución_por_sexo.png`
* **Distribución de Edades:** `reports/distribución_de_edades.png`
* **Promedio de Montos por Distrito:** `reports/promedio_de_montos_por_distrito.png`

### Conclusiones del Proyecto
1. **Efectividad del Proceso ETL y Calidad de Datos:** A partir de **100,500 registros brutos** simulados, el pipeline depuró **500 filas duplicadas** y corrigió **16,962 valores nulos/`NA`** distribuidos en `distrito` (12,276), `sexo` (2,077), `servicio` (1,205), `edad` (803) y `monto` (601), entregando exactamente **100,000 registros únicos y íntegros** cargados en MongoDB (`SaludDigital_2026.pacientes`).
2. **Demanda por Especialidad Médica:** **Medicina General** lidera las atenciones (superando los 17,500 pacientes al absorber los registros imputados por defecto), seguida de manera muy homogénea por **Traumatología, Odontología, Pediatría, Laboratorio y Cardiología** (~16,300 a 16,500 atenciones cada una), lo que evidencia una carga operativa equilibrada entre consultorios.
3. **Perfil Demográfico de los Pacientes:** La población atendida presenta una distribución casi paritaria con ligero predominio del sexo **Femenino (51.0%)** frente al **Masculino (49.0%)**, y un rango etario uniforme entre 1 y 89 años con una **edad promedio de 44.9 años**, reflejando cobertura transversal desde pacientes pediátricos hasta adultos mayores.
4. **Comportamiento de Facturación por Distrito:** **San Isidro** registra el mayor ticket promedio (**S/ 425.31** en 11,068 pacientes), seguido de cerca por **Arequipa (S/ 425.29)** y **La Molina (S/ 425.05)**, mientras que **Cajamarca** presenta el promedio más bajo (**S/ 420.23**). Por volumen acumulado, **Miraflores** concentra la mayor recaudación (**S/ 9,827,106.38** en 23,200 atenciones) debido a la imputación de registros sin distrito asignado.
5. **Arquitectura NoSQL e Integración Continua:** La sincronización por lotes en MongoDB (Compass local y Atlas en la nube), respaldada por 6 commits progresivos en GitHub y 5 builds validados en Jenkins, garantiza trazabilidad completa, escalabilidad y reproducibilidad del flujo Big Data.
