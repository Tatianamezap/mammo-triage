# Roadmap del proyecto

## Fase 1 — Fundamentos técnicos
**Objetivo:** Entrenar un primer modelo con bases públicas y dominar PyTorch.

**Entregables:**
- Entorno configurado (Python, PyTorch, Jupyter/Colab)
- Exploración de CBIS-DDSM y VinDr-Mammo
- Primer modelo de clasificación (benigno vs. sospechoso)
- Métricas base: AUC, sensibilidad, especificidad

**Cursos de apoyo:** Machine Learning, Deep Learning

**Recursos públicos:**
- [CBIS-DDSM](https://wiki.cancerimagingarchive.net/pages/viewpage.action?pageId=22516629) — Mamografías digitalizadas con anotaciones
- [VinDr-Mammo](https://vindr.ai/datasets/mammo) — Mamografías completas con clasificación BI-RADS

---

## Fase 2 — Pregunta clínica y alianzas
**Objetivo:** Definir la pregunta clínica y establecer alianzas con radiólogos e IPS.

**Entregables:**
- Pregunta clínica definida (ej: separar estudios sospechosos de normales según BI-RADS)
- IPS aliada identificada
- Aval de comité de ética
- Plan de cumplimiento de Ley 1581 de protección de datos

**Curso de apoyo:** Ética de la IA

**Preguntas para los radiólogos:**
- ¿Qué clasificación usan? (BI-RADS, otra)
- ¿Cuál es el volumen diario de estudios?
- ¿Cuánto tiempo pasa entre la toma y la lectura?
- ¿Qué criterios usarían para validar una herramienta de priorización?

---

## Fase 3 — Datos y anotación
**Objetivo:** Construir un conjunto de mamografías regionales anonimizadas.

**Entregables:**
- Protocolo de anonimización
- Protocolo de anotación definido con radiólogos
- Conjunto de datos retrospectivo y anonimizado
- Distribución documentada (edad, densidad, equipo, resultado)

**Cursos de apoyo:** Ética de la IA, AI.Ops y Cloud

**Consideraciones:**
- Solo datos retrospectivos (ya tomados)
- Anonimización completa antes de salir de la IPS
- Mínimo dos radiólogos anotando para medir acuerdo inter-observador

---

## Fase 4 — Preprocesamiento
**Objetivo:** Crear un pipeline reproducible para preparar las mamografías.

**Entregables:**
- Lectura y decodificación de archivos DICOM
- Recorte automático de la mama (eliminar fondo y artefactos)
- Normalización de intensidades
- Agrupación de las 4 vistas por examen (CC y MLO, bilateral)
- Pipeline versionado y documentado

**Curso de apoyo:** Visión Artificial

---

## Fase 5 — Modelo de priorización
**Objetivo:** Entrenar un modelo que asigne un puntaje de sospecha por examen.

**Entregables:**
- Comparación de arquitecturas (ResNet, EfficientNet, u otras)
- Modelo que toma las vistas de un examen y produce un puntaje de sospecha
- Curvas ROC y análisis de punto de corte
- Análisis de calibración del puntaje

**Cursos de apoyo:** Deep Learning, Visión Artificial

**Riesgos a monitorear:**
- Fuga de datos (data leakage) entre entrenamiento y prueba
- Desbalance de clases (la mayoría de mamografías son normales)
- Sobreajuste por tamaño del dataset

---

## Fase 6 — Validación y sesgos
**Objetivo:** Evaluar el modelo con datos nunca vistos, desglosando por subgrupos.

**Entregables:**
- Desempeño en conjunto de prueba local
- Desglose por densidad mamaria (ACR A–D)
- Desglose por grupo de edad
- Desglose por equipo de mamografía
- Análisis de equidad: ¿el modelo funciona igual para todos los subgrupos?
- Documento de limitaciones

**Curso de apoyo:** Ética de la IA

---

## Fase 7 — Prototipo y piloto
**Objetivo:** Demostrar el impacto con una simulación y, si es posible, una prueba piloto.

**Entregables:**
- Simulación: "¿cuánto antes se leerían los casos positivos si se reordena la lista?"
- Interfaz mínima para el radiólogo (lista priorizada)
- Prueba en modo silencioso (el sistema corre en paralelo sin afectar la atención)
- Reporte final (Capstone del magíster)

**Curso de apoyo:** Diseño de Sistemas, Capstone

---

## Cronograma tentativo

| Año | Semestre | Fases activas |
|-----|----------|---------------|
| 2027 | S1 | Fase 1 (fundamentos con datos públicos) |
| 2027 | S2 | Fases 1–2 (modelo público + alianzas) |
| 2028 | S1 | Fases 3–4 (datos locales + preprocesamiento) |
| 2028 | S2 | Fases 5–6 (modelo + validación) |
| 2029 | S1 | Fase 7 (prototipo + piloto + Capstone) |
