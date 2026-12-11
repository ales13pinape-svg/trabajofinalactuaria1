# trabajofinalactuaria1
primer trabajo de acturia
#  DEMOGRAFIA_EPI_DB

**Base de datos relacional demográfica, epidemiológica y actuarial**

![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Motor](https://img.shields.io/badge/motor-InnoDB-blue)
![Normalización](https://img.shields.io/badge/normalizaci%C3%B3n-3FN-success)
![Datos](https://img.shields.io/badge/datos-sint%C3%A9ticos-orange)
![Colab](https://img.shields.io/badge/ejecuci%C3%B3n-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

Sistema relacional que almacena y analiza información de **población, natalidad y mortalidad**, **vigilancia epidemiológica** (casos, letalidad, hospitalización), **cobertura de vacunación** y una **tabla de mortalidad actuarial** (qx, lx, ex), con el fin de calcular indicadores de salud pública y de riesgo poblacional.

> Trabajo final de la materia **Administración y manejo de bases de datos**
> Facultad de Actuaría y Ciencia de Datos, Universidad Michoacana de San Nicolás de Hidalgo (UMSNH).

---

##  Contenido

- [Características](#-características)
- [Modelo entidad-relación](#-modelo-entidad-relación)
- [Estructura de la base de datos](#-estructura-de-la-base-de-datos)
- [Datos de prueba](#-datos-de-prueba)
- [Consultas de análisis](#-consultas-de-análisis)
- [Programación en la base de datos](#-programación-en-la-base-de-datos)
- [Optimización](#-optimización)
- [Integridad y calidad de datos](#-integridad-y-calidad-de-datos)
- [Cómo ejecutarlo](#-cómo-ejecutarlo)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Autor](#-autor)

---

##  Características

- **14 tablas** en **tercera forma normal (3FN)**, sin almacenar datos derivados (tasas, edades, semanas epidemiológicas, coberturas y tabla de vida se calculan con vistas y consultas).
- **Integridad completa:** llaves primarias, 16 llaves foráneas (`ON DELETE RESTRICT`, `ON UPDATE CASCADE`), y restricciones `UNIQUE`, `NOT NULL`, `DEFAULT`, `CHECK` y `ENUM`.
- **19 consultas DML** que producen indicadores reales: tasas, estandarización por edad, años de vida potencialmente perdidos, esperanza de vida, curva epidémica y cobertura de vacunación.
- **3 funciones, 6 procedimientos almacenados transaccionales** (`START TRANSACTION` / `COMMIT` / `ROLLBACK`) y **4 disparadores** de auditoría y validación.
- **8 índices**, **5 vistas** y una **tabla particionada** por año (bitácora de auditoría).
- **Reproducible:** el script puede ejecutarse varias veces (limpia el entorno al inicio) y los datos se generaron con una semilla fija.

---

##  Modelo entidad-relación

El modelo contiene 14 entidades agrupadas en bloques: territorio y demografía, catálogos epidemiológicos, hechos demográficos, vigilancia y vacunación, y soporte actuarial y de auditoría.

![Modelo entidad-relación](docs/modelo_er.png)

*PK = llave primaria, FK = llave foránea; la pata de gallo indica el lado "muchos".*

### Supuestos de modelado

- Población y defunciones se manejan **agregadas por estrato** (municipio, año, sexo, grupo de edad), como en las estadísticas vitales oficiales; los casos de vigilancia sí son registros individuales (sin datos personales).
- La causa de defunción es la **causa básica** y usa el mismo catálogo CIE-10 que la vigilancia.
- El municipio de residencia de un caso puede ser distinto al de la unidad que lo notifica (dos relaciones distintas).
- Año demográfico de referencia: **2025**. Vigilancia epidemiológica: **2026**, con corte al 25 de noviembre.
- La tabla de mortalidad cubre edades simples de **0 a 110 años** (`qx = 1` en la edad 110).

---

##  Estructura de la base de datos

| Bloque | Tablas |
| --- | --- |
| Territorio y demografía | `estados`, `municipios`, `grupos_edad`, `poblacion` |
| Catálogos epidemiológicos | `categorias_enfermedad`, `enfermedades`, `unidades_salud`, `vacunas` |
| Hechos demográficos | `nacimientos`, `defunciones` |
| Vigilancia y vacunación | `casos_epidemiologicos`, `cobertura_vacunacion` |
| Soporte actuarial y auditoría | `tabla_mortalidad`, `bitacora_vigilancia` |

### Datos derivados que **no** se almacenan

| Dato derivado | Cómo se obtiene |
| --- | --- |
| Población total, por sexo y densidad | Vista `vw_poblacion_municipio` |
| Tasa bruta de mortalidad | Vista `vw_mortalidad_municipio` |
| Grupo de edad de un caso | `JOIN` por `BETWEEN` contra `edad_min` / `edad_max` |
| Semana epidemiológica | `WEEK(fecha_notificacion, 6)` en `vw_casos_detalle` |
| Cobertura de vacunación y semáforo | Vista `vw_cobertura_vacunacion` |
| lx, dx, Lx, Tx, ex (tabla de vida) | Funciones de ventana sobre `qx` en `vw_tabla_vida` |

> **Excepción documentada:** `bitacora_vigilancia` guarda `caso_id` sin llave foránea porque MySQL no permite FK en tablas particionadas. La integridad se garantiza con el disparador que la alimenta y se comprueba en la verificación de calidad de datos.

---

## Datos de prueba

Todos los datos son **sintéticos** y se generaron con semilla fija. Se inspiran en el orden de magnitud de ocho municipios (Morelia, Uruapan, Zamora, Lázaro Cárdenas y Apatzingán en Michoacán; Guadalajara; León; Iztapalapa), pero **no son cifras oficiales**. La mortalidad sigue un modelo de **Gompertz-Makeham**; la estacionalidad de las enfermedades se construyó con modelos paramétricos.

| Tabla | Registros | Contenido |
| --- | ---: | --- |
| `estados` / `municipios` | 4 / 8 | Michoacán, Jalisco, Guanajuato y Ciudad de México |
| `grupos_edad` | 18 | `<1`, `1-4`, `5-9`, …, `75-79`, `80+` |
| `enfermedades` / `categorias_enfermedad` | 15 / 8 | Dengue, TB, sarampión, tos ferina, varicela, influenza, neumonía, COVID-19, diabetes, infarto, hipertensión, cirrosis, cáncer de pulmón, accidentes y resto |
| `unidades_salud` / `vacunas` | 16 / 6 | Hospitales y centros de salud; SRP, pentavalente, varicela, influenza, COVID-19 y BCG |
| `poblacion` | 1,728 | 8 municipios × 6 años (2020-2025) × 2 sexos × 18 grupos |
| `nacimientos` | 384 | 8 municipios × 6 años × 8 grupos de edad de la madre (10-49) |
| `defunciones` | 9,296 | Por causa básica, 2020-2025 (incluye el pico de COVID-19 de 2020-2021) |
| `casos_epidemiologicos` | 503 | Casos 2026: dengue en lluvias, influenza en invierno, brote de sarampión en Zamora y Uruapan |
| `cobertura_vacunacion` | 280 | Cobertura 2020-2025 por municipio y vacuna |
| `tabla_mortalidad` | 222 | `qx` por sexo, edades 0 a 110 (e₀ = 73.2 hombres y 78.9 mujeres) |

---

## Consultas de análisis

| # | Indicador |
| ---: | --- |
| 1 | Población, participación y densidad por municipio (2025) |
| 2 | Pirámide poblacional de Morelia (2025) e índice de masculinidad |
| 3 | Tasa de crecimiento poblacional 2020-2025 y tiempo de duplicación |
| 4 | Índice de envejecimiento y razón de dependencia (2025) |
| 5 | Tasa bruta de natalidad y tasa global de fecundidad (2025) |
| 6 | Tasa bruta de mortalidad por municipio y variación anual |
| 7 | Principales causas de defunción (2025) |
| 8 | Mortalidad específica por edad y sexo en Michoacán (2025) |
| 9 | Tasa de mortalidad **estandarizada por edad** (método directo, 2025) |
| 10 | **Años de vida potencialmente perdidos (AVP)** por causa (2025) |
| 11 | **Esperanza de vida** y supervivencia por sexo (tabla de vida) |
| 12 | Incidencia de enfermedades notificables 2026 por 100,000 habitantes |
| 13 | **Curva epidémica** del dengue 2026 por semana epidemiológica |
| 14 | Letalidad, hospitalización y oportunidad de notificación por enfermedad |
| 15 | Casos confirmados por grupo de edad y sexo |
| 16 | Municipios sin casos confirmados de sarampión (*anti-join*) |
| 17 | Cobertura de vacunación 2025: los dos municipios más rezagados por vacuna |
| 18 | Cobertura de triple viral (SRP) frente a la incidencia de sarampión |
| 19 | Las tres principales causas de defunción de cada municipio (2025) |

Técnicas utilizadas: `JOIN` múltiples, CTE, funciones de ventana, subconsultas, agregaciones, `anti-join` y estandarización directa.

---

## Programación en la base de datos

| Objeto | Tipo | Propósito |
| --- | --- | --- |
| `fn_grupo_edad` | Función | Devuelve el grupo quinquenal de una edad simple |
| `fn_tasa_por_100k` | Función | Tasa por 100,000 habitantes (`NULL` si la población es 0) |
| `fn_prob_supervivencia` | Función actuarial | Probabilidad de supervivencia ₙpₓ como producto de (1 − qx) |
| `sp_registrar_caso` | Procedimiento | Valida y registra un caso; genera el folio `CE-AAAA-NNNNNN` |
| `sp_actualizar_clasificacion` | Procedimiento | `SOSPECHOSO` → `CONFIRMADO` o `DESCARTADO`, con bloqueo `FOR UPDATE` |
| `sp_cerrar_caso` | Procedimiento | Cierra un caso confirmado como `RECUPERADO` o `DEFUNCION` |
| `sp_registrar_defuncion` | Procedimiento | Inserta defunciones de un estrato (activa el disparador de validación) |
| `sp_proyectar_poblacion` | Procedimiento | Proyecta la población de un año a otro con un factor de crecimiento |
| `sp_cargar_cobertura_json` | Procedimiento | Carga masiva de cobertura desde JSON con `JSON_TABLE` (todo o nada) |
| `trg_casos_ai` / `trg_casos_au` | Disparadores | Bitácora de altas y cambios de clasificación y desenlace |
| `trg_casos_bd` | Disparador | Impide eliminar casos de vigilancia |
| `trg_defunciones_bi` | Disparador | Impide registrar más defunciones que habitantes en el estrato |

**Decisión técnica:** en cada manejador de excepciones se lee primero el error con `GET DIAGNOSTICS` y después se ejecuta `ROLLBACK`, porque el `ROLLBACK` limpia el área de diagnóstico y el mensaje de error saldría `NULL`.

---

## Optimización

**Índices** (se crean *después* de cargar los datos, para que la construcción sea más rápida):

| Índice | Tabla (columnas) |
| --- | --- |
| `idx_poblacion_anio_grupo` | `poblacion (anio, grupo_edad_id)` |
| `idx_nacimientos_anio` | `nacimientos (anio, municipio_id)` |
| `idx_defunciones_causa_anio` | `defunciones (enfermedad_id, anio)` |
| `idx_defunciones_anio_mun` | `defunciones (anio, municipio_id)` |
| `idx_casos_enf_fecha` | `casos_epidemiologicos (enfermedad_id, fecha_notificacion)` |
| `idx_casos_mun_clasif` | `casos_epidemiologicos (municipio_id, clasificacion)` |
| `idx_casos_fecha` | `casos_epidemiologicos (fecha_notificacion)` |
| `idx_cobertura_anio_vacuna` | `cobertura_vacunacion (anio, vacuna_id)` |

**Vistas:** `vw_poblacion_municipio`, `vw_mortalidad_municipio`, `vw_casos_detalle`, `vw_cobertura_vacunacion` (semáforo: verde ≥ 95, amarillo 80 a 94.99, rojo < 80) y `vw_tabla_vida`.

**Particionamiento:** `bitacora_vigilancia` está particionada por rango de `YEAR(fecha_registro)` (`p2025`, `p2026`, `p2027`, `pmax`), lo que permite archivar un año completo con `ALTER TABLE ... DROP PARTITION`.

**Plan de ejecución:** el script corre `EXPLAIN` sobre el conteo de casos de dengue en un rango de fechas y confirma que el optimizador usa `idx_casos_enf_fecha`.

---

## Integridad y calidad de datos

El script incluye **11 pruebas de transacciones y control de errores** (sección 7) y una **verificación final de calidad** (sección 8). Sobre los datos de prueba, todas las reglas de negocio devuelven **0 registros con problema**:

- Casos con notificación anterior al inicio de síntomas
- Casos descartados con desenlace distinto de `NO_APLICA`
- Casos cerrados sin fecha de desenlace
- Casos con edad fuera de todos los grupos de edad
- Casos de enfermedades que no son de notificación obligatoria
- Defunciones que exceden la población del estrato
- Nacimientos con madre fuera de 10-49 años
- Municipios-año con población incompleta (distinta de 36 estratos)
- Tabla de mortalidad con edades incompletas (distinta de 111 por sexo)

**Estado esperado al final de todas las pruebas:** 2,016 filas en `poblacion`, 9,297 en `defunciones`, 505 en `casos_epidemiologicos`, 283 en `cobertura_vacunacion` y 6 en `bitacora_vigilancia`.

---

## Cómo ejecutarlo

### Requisitos

- **MySQL 8.0** (InnoDB). Se usa la colación `utf8mb4_0900_ai_ci`, `JSON_TABLE` y funciones de ventana, por lo que **no es compatible con MySQL 5.7 ni con MariaDB**.

### Opción 1: Google Colab

1. Abre el cuaderno incluido en `notebooks/` en Google Colab.
2. Ejecuta las celdas en orden; el cuaderno levanta MySQL 8.0 y corre el script completo.

### Opción 2: MySQL local

```bash
git clone https://github.com/<tu-usuario>/<tu-repositorio>.git
cd <tu-repositorio>

mysql -u root -p < sql/demografia_epi_db.sql
```

### Orden de las secciones del script

| Sección | Contenido |
| ---: | --- |
| 1 | Limpieza del entorno y creación de la base |
| 2 | Esquema físico (14 tablas) |
| 3 | Carga de datos de prueba |
| 4 | Índices, vistas y plan de ejecución |
| 5 | Funciones, procedimientos y disparadores |
| 6 | Consultas de análisis (19) |
| 7 | Pruebas de transacciones y control de errores |
| 8 | Verificación de integridad y calidad de datos |

>  **Ejecuta el script completo y en orden.** La sección 7 **modifica datos** (nuevos casos, bitácora, población 2026, etc.), por lo que debe correrse *después* de las consultas de la sección 6. Gracias a la limpieza de la sección 1, el script se puede volver a ejecutar desde cero sin errores.

---

## Estructura del repositorio

```text
.
├── README.md
├── docs/
│   ├── modelo_er.png                                      # Diagrama entidad-relación
│   └── Trabajo_final_BD_demografica_epidemiologica.docx   # Informe completo
├── sql/
│   └── demografia_epi_db.sql                              # Script completo (secciones 1 a 8)
└── notebooks/
    └── demografia_epi_db.ipynb                            # Cuaderno para Google Colab
```

---

## Relación con el plan de estudios

El proyecto integra contenidos de la licenciatura en Actuaría y Ciencia de Datos: **demografía** y estadística descriptiva (tasas, estandarización, pirámides de población), **matemáticas actuariales** (tablas de mortalidad, probabilidades de supervivencia, esperanza de vida), **series de tiempo** (curvas epidémicas) y **administración de bases de datos** (modelado, SQL avanzado, transacciones y optimización).

---


Los datos son **completamente sintéticos** y tienen fines académicos. No representan estadísticas oficiales y no deben usarse para tomar decisiones de salud pública.

---

## Autor

**Alessandro Pérez Piña**
Facultad de Actuaría y Ciencia de Datos, UMSNH, 5.º semestre, grupo 1
Docente: Víctor Béjar Tinoco
Noviembre de 2026
