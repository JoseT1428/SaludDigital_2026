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
1. **Cobertura Temporal y Calidad de Datos (ETL):** Se simularon **100,500 registros** comprendidos entre el **1 de enero de 2024 y el 14 de diciembre de 2026**[cite: 19]. Durante la fase de limpieza, el pipeline eliminó **500 registros duplicados** y corrigió **16,962 valores nulos o `NA`** (`distrito`: 12,276; `sexo`: 2,077; `servicio`: 1,205; `edad`: 803; y `monto`: 601), consolidando exactamente **100,000 pacientes únicos y validados** en MongoDB Atlas (`SaludDigital_2026.pacientes`)[cite: 18, 20].
2. **Demanda por Especialidad Médica:** **Medicina General** encabeza el volumen de atención (superando los 17,500 pacientes al absorber los registros imputados por defecto), seguida de manera uniforme por **Traumatología, Odontología, Pediatría, Laboratorio y Cardiología** (alrededor de 16,300 a 16,500 atenciones cada una), reflejando una demanda equilibrada entre especialidades[cite: 24].
3. **Perfil Demográfico de la Población Atendida:** La distribución por sexo muestra un ligero predominio del grupo **Femenino (51.0%)** sobre el **Masculino (49.0%)**[cite: 23]. En cuanto a la edad, los pacientes abarcan desde 1 hasta 89 años con una **media de 44.9 años**, evidenciando atención transversal en todos los grupos etarios[cite: 20, 22].
4. **Ticket Promedio y Recaudación por Distrito:** **San Isidro** registra el monto promedio más alto por atención (**S/ 425.31** en 11,068 pacientes), seguido por **Arequipa (S/ 425.29)** y **La Molina (S/ 425.05)**, mientras que **Cajamarca** presenta el promedio más bajo (**S/ 420.23**)[cite: 21, 25]. En recaudación acumulada, **Miraflores** lidera con **S/ 9,827,106.38** (23,200 pacientes) debido a la imputación de registros sin distrito asignado[cite: 21, 25].
5. **Escalabilidad e Integración Continua:** El almacenamiento distribuido en MongoDB Atlas, orquestado mediante `main.ipynb` y respaldado por control de versiones en GitHub y ejecución automatizada en Jenkins, garantiza trazabilidad completa y reproducibilidad en cada fase del flujo Big Data.
