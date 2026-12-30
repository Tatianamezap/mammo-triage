# Mammo-Triage: Priorización Inteligente de Mamografías

Herramienta de visión por computador que prioriza mamografías de tamizaje según nivel de sospecha, para que los radiólogos lean primero los estudios con mayor probabilidad de hallazgos.

**Población objetivo:** mujeres de la región Caribe colombiana, que registra la mayor mortalidad por cáncer de mama del país. En Colombia, menos de la mitad de los casos nuevos se detecta en etapa temprana.

> La herramienta **apoya** al radiólogo; nunca diagnostica ni lo reemplaza.

---

## Motivación

El flujo actual de lectura de mamografías sigue un orden secuencial (por llegada). Esto significa que un estudio altamente sospechoso puede quedar en cola mientras se leen estudios normales. Un sistema de priorización reordena la lista de trabajo para que los casos con mayor nivel de sospecha se lean primero, reduciendo el tiempo hasta la detección.

## Fases del proyecto

| # | Fase | Entregable clave |
|---|------|------------------|
| 1 | **Fundamentos técnicos** | Modelo inicial con datos públicos (CBIS-DDSM, VinDr-Mammo) |
| 2 | **Pregunta clínica y alianzas** | IPS aliada, aval ético, cumplimiento Ley 1581 |
| 3 | **Datos y anotación** | Conjunto de mamografías regionales anonimizadas |
| 4 | **Preprocesamiento** | Pipeline DICOM → recorte → normalización → vistas CC/MLO |
| 5 | **Modelo de priorización** | Puntaje de sospecha por examen |
| 6 | **Validación y sesgos** | Desempeño desglosado por densidad, edad y equipo |
| 7 | **Prototipo y piloto** | Lista priorizada + interfaz + prueba en modo silencioso |

Consulta [`docs/roadmap.md`](docs/roadmap.md) para el detalle de cada fase.

## Estructura del repositorio

```
mammo-triage/
├── data/                  # Datos (NO se suben al repo)
├── docs/                  # Documentación del proyecto
│   └── roadmap.md         # Detalle de cada fase
├── notebooks/             # Jupyter notebooks de exploración
├── src/                   # Código fuente
│   ├── preprocesamiento/  # Lectura DICOM, recorte, normalización
│   ├── modelo/            # Arquitecturas y entrenamiento
│   └── evaluacion/        # Métricas, análisis de sesgos
├── resultados/            # Figuras, reportes, métricas
├── CLAUDE.md              # Prompt de mentor IA
├── requirements.txt       # Dependencias de Python
└── README.md
```

## Estado actual

**Fase 1 — Fundamentos técnicos** (en progreso)

- [ ] Configurar entorno Python + PyTorch
- [ ] Descargar y explorar CBIS-DDSM
- [ ] Primer modelo de clasificación con datos públicos

## Requisitos

- Python 3.10+
- PyTorch
- Ver [`requirements.txt`](requirements.txt) para la lista completa

```bash
pip install -r requirements.txt
```

## Principios del proyecto

- **Apoyo, no reemplazo:** la herramienta asiste al radiólogo, nunca diagnostica.
- **Privacidad primero:** datos anonimizados, Ley 1581 de 2012, aval de comité de ética.
- **Evaluación de sesgos:** desempeño desglosado por densidad mamaria, edad, equipo y origen de datos.
- **Reproducibilidad:** código versionado, semillas fijas, pipelines documentados.
- **Sin promesas clínicas:** no se prometen resultados clínicos no demostrados.

## Autora

**Tatiana Meza** — Ingeniera Biomédica (Universidad EIA, Colombia)
Conversion Engineer en Materialise | Estudiante de Magíster en IA (Universidad Adolfo Ibáñez, 2027–2029)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tatiana-mar%C3%ADa-meza-pernett)

## Licencia

Este proyecto es de uso académico y de investigación. Ver [LICENSE](LICENSE) para más detalles.
